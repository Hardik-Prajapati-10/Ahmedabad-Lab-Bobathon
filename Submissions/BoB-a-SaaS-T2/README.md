# S3 Generic Implementation - README
## Overview
This document describes the implementation of a generic, configuration-driven S3 bucket provisioning system for MAS components. The solution eliminates code duplication and allows each component to define any number of S3 buckets through YAML configuration.
## Problem Statement
### Before
- **Hardcoded Structure**: All components were forced to have exactly 3 buckets (doclinks, custfiles, logs)
- **Code Duplication**: Separate Terraform files for each component with identical structure
- **Inflexible**: MVI component needs only 1 bucket (images), but was forced to have 3
- **Maintenance Burden**: Adding new components required duplicating template code
### After
- **Configuration-Driven**: Each component defines its own buckets in YAML
- **No Duplication**: Single template generates all components
- **Flexible**: Any component can have any number of buckets
- **Easy Maintenance**: Add new components by updating YAML only
## Architecture
### Components
```
┌─────────────────────────────────────────────────────────────┐
│                    s3-buckets-config.yaml                    │
│              (Component Bucket Definitions)                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                  CLI: gitops_iac function                    │
│         (Reads YAML, exports as S3_BUCKET_CONFIG)           │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              Template: ibm-iac-main.yaml.j2                  │
│        (Loops through config, generates Terraform)           │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                   Generated: main.tf                         │
│            (Component-specific Terraform code)               │
└─────────────────────────────────────────────────────────────┘
```
## Files Changed
### 1. Configuration File (NEW)
**Location**: `saas-envs/gitops/{region}/{instance}/s3-buckets-config.yaml`
**Purpose**: Define S3 buckets per component
**Structure**:
```yaml
component_name:
  buckets:
    bucket_name:
      access_level: "rw" | "ro"
      secret_suffix: "path/to/secret"
      expiration: null | {days: N}
      iam_users:
        - name: "user_name"
          access_level: "rw" | "ro"
```
**Example**:
```yaml
manage:
  buckets:
    doclinks:
      access_level: "rw"
      secret_suffix: "manage_attachments/cos-attachments"
      expiration: null
      iam_users:
        - name: "doclinks"
          access_level: "rw"
    custfiles:
      access_level: "rw"
      secret_suffix: "manage_custfiles/cos-custfiles"
      expiration:
        days: 366
      iam_users:
        - name: "custfiles"
          access_level: "rw"
    logs:
      access_level: "ro"
      secret_suffix: "manage_logging/cos-logging"
      expiration: null
      iam_users:
        - name: "logs_rw"
          access_level: "rw"
        - name: "logs_ro"
          access_level: "ro"
mvi:
  buckets:
    images:
      access_level: "rw"
      secret_suffix: "mvi_images/cos-images"
      expiration: null
      iam_users:
        - name: "images"
          access_level: "rw"
```
### 2. CLI Function (MODIFIED)
**Location**: `cli/image/cli/mascli/functions/gitops_iac`
**Function**: `gitops_iac_generate_common_files()`
**Changes**:
```bash
# Added S3 configuration loading
S3_CONFIG_FILE="${TASK_WORKING_DIR}/${GITHUB_REPO}/${REGION_NAME}/instances/${MAS_INSTANCE_ID}/s3-buckets-config.yaml"
if [[ -f "$S3_CONFIG_FILE" ]]; then
  echo "Loading S3 bucket configuration from: ${S3_CONFIG_FILE}"
  if command -v yq &> /dev/null; then
    export S3_BUCKET_CONFIG=$(yq eval -o=json "$S3_CONFIG_FILE")
  elif command -v python3 &> /dev/null; then
    export S3_BUCKET_CONFIG=$(python3 -c "import yaml; import json; print(json.dumps(yaml.safe_load(open('$S3_CONFIG_FILE'))))")
  fi
  echo "S3_BUCKET_CONFIG loaded for main.tf generation"
fi
```
**Dependencies**: Requires `yq` or `python3` with PyYAML
### 3. Template File (MODIFIED)
**Location**: `cli/image/cli/mascli/templates/gitops/appset-configs/cluster/instance/ibm-iac-main.yaml.j2`
**Changes**:
- Removed all legacy S3 code (S3_COMPONENTS fallback, hardcoded 3-bucket structure)
- Added dynamic S3 configuration from S3_BUCKET_CONFIG
- Reduced from 296 lines to 197 lines (33% reduction)
**Key Sections**:
#### S3 Locals Generation
```jinja2
{%- if S3_BUCKET_CONFIG %}
{%- for component_name, component_data in S3_BUCKET_CONFIG.items() %}
  # IAM User ARNs
  iam_user_arns_{{ component_name }} = {
{%- for bucket_name, bucket_config in component_data.buckets.items() %}
{%- for iam_user in bucket_config.iam_users %}
    {{ iam_user.name }} = "${var.iam_user_arn_prefix_{{ component_name }}}-{{ iam_user.name }}-{{ iam_user.access_level }}"
{%- endfor %}
{%- endfor %}
  }
  
  # S3 IAM Users List, IAM Users by Bucket, etc.
  # ... (similar dynamic generation)
{%- endfor %}
{%- endif %}
```
#### S3 Bucket Definitions
```jinja2
{%- if S3_BUCKET_CONFIG %}
{%- for component_name, component_data in S3_BUCKET_CONFIG.items() %}
      {{ component_name }}_s3buckets = {
{%- for bucket_name, bucket_config in component_data.buckets.items() %}
        {{ bucket_name }} = {
          name_prefix          = var.name_prefix
          create               = var.create_bucket
          name                 = "${var.s3bucket_name_prefix_{{ component_name }}}-{{ bucket_name }}"
          id                   = "${var.s3bucket_name_prefix_{{ component_name }}}-{{ bucket_name }}"
          access_level         = "{{ bucket_config.access_level }}"
          s3_bucket_arn        = "arn:aws:s3:::${var.s3bucket_name_prefix_{{ component_name }}}-{{ bucket_name }}"
          secret_suffix        = "{{ bucket_config.secret_suffix }}"
          cos_secret_format    = false
          manage_secret_format = true
          expiration           = {{ bucket_config.expiration | tojson }}
        }
{%- endfor %}
      }
{%- endfor %}
{%- endif %}
```
### 4. Files Deleted
- `cli/image/cli/mascli/templates/gitops/appset-configs/cluster/instance/ibm-iac-main-dynamic.yaml.j2` (merged into main)
### 5. Files Not Changed (EFS)
- EFS configuration remains with original implementation
- No changes to EFS-related code
## Usage
### For New Instances
1. **Create Configuration File**
   ```bash
   # Create s3-buckets-config.yaml in instance directory
   vi saas-envs/gitops/{region}/{instance}/s3-buckets-config.yaml
   ```
2. **Define Components and Buckets**
   ```yaml
   component_name:
     buckets:
       bucket_name:
         access_level: "rw"
         secret_suffix: "path/to/secret"
         expiration: null
         iam_users:
           - name: "user_name"
             access_level: "rw"
   ```
3. **Run Tekton Pipeline**
   - Pipeline automatically detects and uses the configuration
   - Generates component-specific Terraform files
   - Provisions AWS S3 resources
### For Existing Instances
**Migration Steps**:
1. **Analyze Current Setup**
   ```bash
   # Check existing Terraform files
   ls mas-aws-build/us-east-1/instances/inst*/s3-*.tf
   ls mas-aws-build/us-east-1/instances/inst*/iampolicy-*.tf
   ```
2. **Create Configuration**
   - Extract bucket definitions from existing `s3-instance-{component}.tf` files
   - Convert to YAML format in `s3-buckets-config.yaml`
3. **Validate**
   - Ensure all buckets are defined
   - Verify IAM users match existing setup
   - Check access levels and expiration policies
4. **Deploy**
   - Run pipeline with new configuration
   - Verify generated Terraform matches expectations
   - Apply changes
## Examples
### Example 1: Manage Component (3 Buckets)
```yaml
manage:
  buckets:
    doclinks:
      access_level: "rw"
      secret_suffix: "manage_attachments/cos-attachments"
      expiration: null
      iam_users:
        - name: "doclinks"
          access_level: "rw"
    custfiles:
      access_level: "rw"
      secret_suffix: "manage_custfiles/cos-custfiles"
      expiration: {days: 366}
      iam_users:
        - name: "custfiles"
          access_level: "rw"
    logs:
      access_level: "ro"
      secret_suffix: "manage_logging/cos-logging"
      expiration: null
      iam_users:
        - name: "logs_rw"
          access_level: "rw"
        - name: "logs_ro"
          access_level: "ro"
```
### Example 2: MVI Component (1 Bucket)
```yaml
mvi:
  buckets:
    images:
      access_level: "rw"
      secret_suffix: "mvi_images/cos-images"
      expiration: null
      iam_users:
        - name: "images"
          access_level: "rw"
```
### Example 3: Predict Component (2 Buckets)
```yaml
predict:
  buckets:
    data:
      access_level: "rw"
      secret_suffix: "predict_data/cos-data"
      expiration: {days: 90}
      iam_users:
        - name: "data"
          access_level: "rw"
    logs:
      access_level: "ro"
      secret_suffix: "predict_logging/cos-logging"
      expiration: {days: 30}
      iam_users:
        - name: "logs"
          access_level: "ro"
```
## Benefits
### 1. Flexibility
- **Any Number of Buckets**: Components can have 1, 2, 3, or N buckets
- **Custom Configuration**: Each bucket has its own settings
- **Component-Specific**: Different components have different requirements
### 2. No Code Duplication
- **Single Template**: One template generates all components
- **DRY Principle**: Don't Repeat Yourself
- **Maintainable**: Changes in one place affect all components
### 3. Easy to Extend
- **Add Components**: Just update YAML, no template changes
- **Modify Buckets**: Change configuration, not code
- **Version Control**: YAML files track changes easily
### 4. Type Safety
- **YAML Validation**: Structure can be validated
- **Clear Schema**: Easy to understand and follow
- **Documentation**: Self-documenting configuration
## Troubleshooting
### Issue: Configuration Not Loaded
**Symptom**: Template uses legacy code instead of configuration
**Solution**:
1. Check file exists: `saas-envs/gitops/{region}/{instance}/s3-buckets-config.yaml`
2. Verify YAML syntax: `yq eval s3-buckets-config.yaml`
3. Check CLI function logs for loading messages
### Issue: Invalid YAML Structure
**Symptom**: Template fails to render or generates incorrect Terraform
**Solution**:
1. Validate YAML syntax: `yq eval s3-buckets-config.yaml`
2. Check required fields: `buckets`, `access_level`, `secret_suffix`, `iam_users`
3. Verify indentation (YAML is whitespace-sensitive)
### Issue: Missing Dependencies
**Symptom**: CLI function fails to parse YAML
**Solution**:
1. Install yq: `brew install yq` (macOS) or download from GitHub
2. Or ensure python3 with PyYAML: `pip3 install pyyaml`
## Testing
### Unit Testing
```bash
# Test YAML parsing
yq eval s3-buckets-config.yaml
# Test JSON conversion
yq eval -o=json s3-buckets-config.yaml
```
### Integration Testing
```bash
# Test template rendering
export S3_BUCKET_CONFIG=$(yq eval -o=json s3-buckets-config.yaml)
jinjanate ibm-iac-main.yaml.j2 > test-main.tf
# Verify generated Terraform
terraform fmt test-main.tf
terraform validate
```
### End-to-End Testing
1. Create test instance with configuration
2. Run Tekton pipeline
3. Verify generated Terraform files
4. Apply and verify AWS resources
## Future Enhancements
### Potential Improvements
1. **Schema Validation**: Add JSON schema for s3-buckets-config.yaml
2. **Configuration Templates**: Provide templates for common patterns
3. **Migration Tool**: Automate conversion from old to new format
4. **Validation Script**: Pre-deployment configuration validation
5. **Documentation Generator**: Auto-generate docs from configuration
### Considerations
- **Backward Compatibility**: Maintain support for legacy approach during transition
- **Testing**: Comprehensive testing before production deployment
- **Documentation**: Keep this README updated with changes
- **Training**: Ensure team understands new approach
## Support
### Questions or Issues
- Check this README first
- Review example configurations
- Test with small changes first
- Contact DevOps team for assistance
### Contributing
- Follow existing patterns
- Update documentation
- Test thoroughly
- Submit pull requests
## Changelog
### Version 1.0.0 (2025-12-15)
- Initial implementation of configuration-driven S3 provisioning
- Removed legacy hardcoded 3-bucket structure
- Added s3-buckets-config.yaml support
- Updated CLI function to load configuration
- Modified template to use dynamic generation
- Reduced template size by 33%
- Documented usage and examples
## References
- **Jinja2 Documentation**: https://jinja.palletsprojects.com/
- **Terraform AWS S3**: https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket
- **YAML Specification**: https://yaml.org/spec/
- **yq Tool**: https://github.com/mikefarah/yq
---
**Last Updated**: 2025-12-15
**Version**: 1.0.0
**Author**: BoB-a-SaaS-T2