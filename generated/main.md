<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-virtual-machine?ref=1.11.0"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.14 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | > 4.0, < 6.0 |
| <a name="requirement_random"></a> [random](#requirement\_random) | ~> 3.5 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | > 4.0, < 6.0 |
| <a name="provider_random"></a> [random](#provider\_random) | ~> 3.5 |
| <a name="provider_terraform"></a> [terraform](#provider\_terraform) | n/a |
| <a name="provider_tls"></a> [tls](#provider\_tls) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_linux_virtual_machine.linux_vm](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_virtual_machine) | resource |
| [azurerm_maintenance_assignment_virtual_machine.main](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/maintenance_assignment_virtual_machine) | resource |
| [azurerm_managed_disk.datadisks_create](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/managed_disk) | resource |
| [azurerm_managed_disk.osdisk_create](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/managed_disk) | resource |
| [azurerm_network_interface.nic](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_interface) | resource |
| [azurerm_role_assignment.role](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_virtual_machine_data_disk_attachment.datadisks_attach](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_data_disk_attachment) | resource |
| [azurerm_virtual_machine_extension.aad_extension_linux](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension) | resource |
| [azurerm_virtual_machine_extension.aad_extension_windows](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension) | resource |
| [azurerm_virtual_machine_extension.avd_register_session_host](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension) | resource |
| [azurerm_virtual_machine_extension.custom_script_extension](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension) | resource |
| [azurerm_virtual_machine_extension.disk_encryption_linux](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension) | resource |
| [azurerm_virtual_machine_extension.disk_encryption_windows](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension) | resource |
| [azurerm_virtual_machine_extension.extension](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension) | resource |
| [azurerm_windows_virtual_machine.win_vm](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/windows_virtual_machine) | resource |
| [random_password.passwd](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password) | resource |
| [terraform_data.power_action_gate](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/resources/data) | resource |
| [tls_private_key.rsa](https://registry.terraform.io/providers/hashicorp/tls/latest/docs/resources/private_key) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | A container that holds related resources for an Azure solution | `string` | n/a | yes |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | The ID of the subnet that the VM should use | `string` | n/a | yes |
| <a name="input_virtual_machine_name"></a> [virtual\_machine\_name](#input\_virtual\_machine\_name) | The name of the virtual machine. Max 15 characters if os\_flavor is set to `windows` | `string` | n/a | yes |
| <a name="input_additional_capabilities"></a> [additional\_capabilities](#input\_additional\_capabilities) | Additional capabilities for the VM | <pre>object({<br>    ultra_ssd_enabled   = optional(bool, false)<br>    hibernation_enabled = optional(bool, true)<br>  })</pre> | `null` | no |
| <a name="input_admin_password"></a> [admin\_password](#input\_admin\_password) | The Password which should be used for the local-administrator on this Virtual Machine | `string` | `null` | no |
| <a name="input_admin_ssh_key_data"></a> [admin\_ssh\_key\_data](#input\_admin\_ssh\_key\_data) | specify the path to the existing SSH key to authenticate Linux virtual machine | `string` | `null` | no |
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | The username of the local administrator used for the Virtual Machine. | `string` | `"sysadmin"` | no |
| <a name="input_allow_extension_operations"></a> [allow\_extension\_operations](#input\_allow\_extension\_operations) | Enable or disable VM extension operations? Defaults to true. | `bool` | `true` | no |
| <a name="input_availability_set_id"></a> [availability\_set\_id](#input\_availability\_set\_id) | Attach the vm to a availability set. Only 'availability\_zone' or 'availability\_set\_id' can be used | `string` | `null` | no |
| <a name="input_availability_zone"></a> [availability\_zone](#input\_availability\_zone) | Set to a zone if you want the vm placed in a specific availability zone. One module instance supports only a single zone. | `number` | `null` | no |
| <a name="input_avd_register_session_host"></a> [avd\_register\_session\_host](#input\_avd\_register\_session\_host) | Register VM to a host pool. Only works for Windows VMs and it needs to be aad joined | <pre>object({<br>    #     # https://github.com/Azure/RDS-Templates/blob/master/ARM-wvd-templates/DSC/Configuration.zip (requires fw opening)<br>    # https://github.com/Azure/RDS-Templates/issues/790<br>    # Finding the latest extension version can be done via Azure Portal --> AVD quickstart --> View template<br>    module_url              = optional(string, "https://wvdportalstorageblob.blob.core.windows.net/galleryartifacts/Configuration_1.0.02790.438.zip")<br>    host_pool_name          = string<br>    registration_info_token = string<br>    aad_join                = optional(bool, true)<br>  })</pre> | `null` | no |
| <a name="input_bypass_platform_safety_checks_on_user_schedule_enabled"></a> [bypass\_platform\_safety\_checks\_on\_user\_schedule\_enabled](#input\_bypass\_platform\_safety\_checks\_on\_user\_schedule\_enabled) | Set to true if platform safety checks should be bypassed on user schedule. Defaults to false. | `bool` | `true` | no |
| <a name="input_custom_image"></a> [custom\_image](#input\_custom\_image) | Provide the custom image to this module if the default variants are not sufficient | <pre>object({<br>    publisher = string<br>    offer     = string<br>    sku       = string<br>    version   = optional(string, "latest")<br>  })</pre> | `null` | no |
| <a name="input_custom_script_extension"></a> [custom\_script\_extension](#input\_custom\_script\_extension) | Run a custom script on VM. See https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-windows for more information. Also works for Linux VMs. | <pre>object({<br>    command_to_execute     = string<br>    script_urls            = list(string)<br>    rerun_script_extension = optional(number, 0)<br>  })</pre> | `null` | no |
| <a name="input_datadisks"></a> [datadisks](#input\_datadisks) | The disks to create and attach | <pre>map(object({<br>    size          = string<br>    type          = string<br>    caching       = string<br>    lun           = number<br>    override_name = optional(string, null)<br>  }))</pre> | `{}` | no |
| <a name="input_dedicated_host_id"></a> [dedicated\_host\_id](#input\_dedicated\_host\_id) | The ID of a Dedicated Host where this machine should be run on. | `string` | `null` | no |
| <a name="input_disable_password_authentication"></a> [disable\_password\_authentication](#input\_disable\_password\_authentication) | Should Password Authentication be disabled on this Virtual Machine? Defaults to true. Only valid for Linux Virtual Machines. | `bool` | `true` | no |
| <a name="input_disk_controller_type"></a> [disk\_controller\_type](#input\_disk\_controller\_type) | The disk controller type for the VM. Possible values are 'SCSI' and 'NVMe'. Defaults to 'SCSI'. | `string` | `null` | no |
| <a name="input_dns_servers"></a> [dns\_servers](#input\_dns\_servers) | List of dns servers to use for network interface | `list(string)` | `[]` | no |
| <a name="input_enable_aad_login"></a> [enable\_aad\_login](#input\_enable\_aad\_login) | Set to true if you want to enable AAD Login VM extension | `bool` | `false` | no |
| <a name="input_enable_accelerated_networking"></a> [enable\_accelerated\_networking](#input\_enable\_accelerated\_networking) | Should Accelerated Networking be enabled? Defaults to false. | `bool` | `false` | no |
| <a name="input_enable_automatic_updates"></a> [enable\_automatic\_updates](#input\_enable\_automatic\_updates) | Enable automatic updates of windows VM? Defaults to true. | `bool` | `true` | no |
| <a name="input_enable_disk_encryption"></a> [enable\_disk\_encryption](#input\_enable\_disk\_encryption) | Set to true if disk encryption is not necessary. | `bool` | `false` | no |
| <a name="input_enable_managed_identity"></a> [enable\_managed\_identity](#input\_enable\_managed\_identity) | Set to true if the machine should be equipped with a managed identity. Defaults to false. | `bool` | `false` | no |
| <a name="input_encrypt_operation"></a> [encrypt\_operation](#input\_encrypt\_operation) | Value for which encrypt operation. Defaults to EnableEncryption. | `string` | `"EnableEncryption"` | no |
| <a name="input_encryption_algorithm"></a> [encryption\_algorithm](#input\_encryption\_algorithm) | Encryption Algorithm. Defaults to RSA-OAEP. | `string` | `"RSA-OAEP"` | no |
| <a name="input_encryption_at_host_enabled"></a> [encryption\_at\_host\_enabled](#input\_encryption\_at\_host\_enabled) | Enable or disable encryption at host. Cannot be used with Azure Disk Encryption. Defaults to false. | `bool` | `true` | no |
| <a name="input_encryption_key_url"></a> [encryption\_key\_url](#input\_encryption\_key\_url) | URL to Key Encrypt Key (KEK) | `string` | `""` | no |
| <a name="input_encryption_key_vault_id"></a> [encryption\_key\_vault\_id](#input\_encryption\_key\_vault\_id) | Key vault id if encrypting disks. Remember to allow for disk encryption usage. | `string` | `null` | no |
| <a name="input_encryption_key_vault_uri"></a> [encryption\_key\_vault\_uri](#input\_encryption\_key\_vault\_uri) | Key vault uri if encrypting disks. Must be in same subscription. | `string` | `null` | no |
| <a name="input_generate_admin_ssh_key"></a> [generate\_admin\_ssh\_key](#input\_generate\_admin\_ssh\_key) | Generates a secure private key and encodes it as PEM. | `bool` | `true` | no |
| <a name="input_host_name"></a> [host\_name](#input\_host\_name) | Override the hostname of the virtual machine. | `string` | `null` | no |
| <a name="input_hotpatching_enabled"></a> [hotpatching\_enabled](#input\_hotpatching\_enabled) | Enable or disable hotpatching for the VM. Defaults to false. | `bool` | `false` | no |
| <a name="input_ipconfig_name"></a> [ipconfig\_name](#input\_ipconfig\_name) | Name of ipconfig if applicable. Defaults to ipconfig01. | `string` | `"ipconfig01"` | no |
| <a name="input_license_type"></a> [license\_type](#input\_license\_type) | Specifies the type of on-premise license which should be used for this Virtual Machine. Possible values are None, Windows\_Client and Windows\_Server. | `string` | `"None"` | no |
| <a name="input_linux_distribution_name"></a> [linux\_distribution\_name](#input\_linux\_distribution\_name) | Variable to pick an OS flavour for Linux based VM. | `string` | `"ubuntu2404"` | no |
| <a name="input_location"></a> [location](#input\_location) | The Azure Region in which all resources should be created | `string` | `"norwayeast"` | no |
| <a name="input_maintenance_configuration_id"></a> [maintenance\_configuration\_id](#input\_maintenance\_configuration\_id) | The ID of the Maintenance Configuration to use for this Virtual Machine. patch\_mode must be set to AutomaticByPlatform. | `string` | `null` | no |
| <a name="input_managed_identity_roles"></a> [managed\_identity\_roles](#input\_managed\_identity\_roles) | List of roles to assign to the managed identity | <pre>map(object({<br>    role_definition_name = string<br>    scope                = string<br>  }))</pre> | `{}` | no |
| <a name="input_nic_name"></a> [nic\_name](#input\_nic\_name) | Override the network interface name. If not set, the name will be generated from the virtual machine name. | `string` | `null` | no |
| <a name="input_os_disk_name"></a> [os\_disk\_name](#input\_os\_disk\_name) | Override the OS disk name. If not set, the name will be generated from the virtual machine name. | `string` | `null` | no |
| <a name="input_os_disk_size_gb"></a> [os\_disk\_size\_gb](#input\_os\_disk\_size\_gb) | Override the OS disk size the size used in the image this Virtual Machine is sourced from. | `number` | `null` | no |
| <a name="input_os_disk_storage_account_type"></a> [os\_disk\_storage\_account\_type](#input\_os\_disk\_storage\_account\_type) | The Type of Storage Account which should back this the Internal OS Disk. Possible values include Standard\_LRS, StandardSSD\_LRS and Premium\_LRS. | `string` | `"Premium_LRS"` | no |
| <a name="input_os_flavor"></a> [os\_flavor](#input\_os\_flavor) | Specify the flavor of the operating system image to deploy Virtual Machine. Valid values are `windows` and `linux` | `string` | `"windows"` | no |
| <a name="input_osdisk"></a> [osdisk](#input\_osdisk) | Optional custom osdisk settings. This setting should only be used when the VM is created from a snapshot | <pre>object({<br>    create_option = optional(string, "Copy")<br>    override_name = optional(string, null)<br>  })</pre> | `null` | no |
| <a name="input_patch_assessment_mode"></a> [patch\_assessment\_mode](#input\_patch\_assessment\_mode) | Possible values are ImageDefault, AutomaticByPlatform | `string` | `"AutomaticByPlatform"` | no |
| <a name="input_patch_mode"></a> [patch\_mode](#input\_patch\_mode) | Possible values are Manual, AutomaticByOS, AutomaticByPlatform and ImageDefault | `string` | `"AutomaticByPlatform"` | no |
| <a name="input_private_ip_address"></a> [private\_ip\_address](#input\_private\_ip\_address) | The Static IP Address which should be used. This is valid only when `private_ip_address_allocation` is set to `Static` | `string` | `null` | no |
| <a name="input_private_ip_address_allocation_type"></a> [private\_ip\_address\_allocation\_type](#input\_private\_ip\_address\_allocation\_type) | The allocation method used for the Private IP Address. Possible values are Dynamic and Static. | `string` | `"Dynamic"` | no |
| <a name="input_provision_vm_agent"></a> [provision\_vm\_agent](#input\_provision\_vm\_agent) | Enable or disable provision of VM agent? Defaults to true. | `bool` | `true` | no |
| <a name="input_secure_boot_enabled"></a> [secure\_boot\_enabled](#input\_secure\_boot\_enabled) | Enable or disable Secure Boot for the VM. | `bool` | `true` | no |
| <a name="input_source_image_id"></a> [source\_image\_id](#input\_source\_image\_id) | The ID of an Image which each Virtual Machine should be based on | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | A map of tags to add to all resources | `map(string)` | `null` | no |
| <a name="input_timezone"></a> [timezone](#input\_timezone) | Time zone for virtual machine. Defaults to 'W. Europe Standard Time'. https://jackstromberg.com/2017/01/list-of-time-zones-consumed-by-azure/ | `string` | `"W. Europe Standard Time"` | no |
| <a name="input_type_handler_version"></a> [type\_handler\_version](#input\_type\_handler\_version) | Type handler version of the VM extension to use. Defaults to 2.2 on Windows and 1.1 on Linux | `string` | `null` | no |
| <a name="input_virtual_machine_size"></a> [virtual\_machine\_size](#input\_virtual\_machine\_size) | The Virtual Machine SKU for the Virtual Machine, Default is Standard\_B2as\_v2 | `string` | `"Standard_B2as_v2"` | no |
| <a name="input_vm_agent_platform_updates_enabled"></a> [vm\_agent\_platform\_updates\_enabled](#input\_vm\_agent\_platform\_updates\_enabled) | (DEPRECATED - remove in next major version bump) Enable or disable VM Agent platform updates. Defaults to true. | `bool` | `true` | no |
| <a name="input_vm_extension"></a> [vm\_extension](#input\_vm\_extension) | Argument to create `azurerm_virtual_machine_extension` resource, the argument descriptions could be found at [the document](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension). | <pre>object({<br>    name                        = string<br>    publisher                   = string<br>    type                        = string<br>    type_handler_version        = string<br>    auto_upgrade_minor_version  = optional(bool)<br>    automatic_upgrade_enabled   = optional(bool)<br>    failure_suppression_enabled = optional(bool, false)<br>    settings                    = optional(string)<br>    protected_settings          = optional(string)<br>    protected_settings_from_key_vault = optional(object({<br>      secret_url      = string<br>      source_vault_id = string<br>    }))<br>  })</pre> | `null` | no |
| <a name="input_vm_power_action"></a> [vm\_power\_action](#input\_vm\_power\_action) | The power action to perform on the VM. Possible values are 'power\_on', 'power\_off', or 'restart'. If not specified, no power action is taken. | `string` | `"power_on"` | no |
| <a name="input_volume_type"></a> [volume\_type](#input\_volume\_type) | Value for which disks to encrypt. Defaults to All. | `string` | `"All"` | no |
| <a name="input_vtpm_enabled"></a> [vtpm\_enabled](#input\_vtpm\_enabled) | Enable or disable Virtual Trusted Platform Module (vTPM) for the VM. | `bool` | `true` | no |
| <a name="input_windows_distribution_name"></a> [windows\_distribution\_name](#input\_windows\_distribution\_name) | Variable to pick an OS flavour for Windows based VM. | `string` | `"windows2025az"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_admin_ssh_key_private"></a> [admin\_ssh\_key\_private](#output\_admin\_ssh\_key\_private) | The generated private key data in PEM format |
| <a name="output_admin_ssh_key_public"></a> [admin\_ssh\_key\_public](#output\_admin\_ssh\_key\_public) | The generated public key data in PEM format |
| <a name="output_virtual_machine"></a> [virtual\_machine](#output\_virtual\_machine) | The Virtual Machine object |
| <a name="output_windows_vm_password"></a> [windows\_vm\_password](#output\_windows\_vm\_password) | Password for the windows VM |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 1.11.0 (2026-07-29)
* PR [#31](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/31) - Multi-repo update: support azurerm 5.0

```
Upgrades the module's constraints to work with azurerm 5.0
Fixes breaking changes in the upgrade (if any)
```

## 1.10.1 (2026-03-31)
* PR [#30](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/30) - Do not power on for changes only needed for initial setup

```
The session registrations token is only used on first registration, not for every time it is rotated. Avoid turning on the VMs just because the token has been rotated.

https://learn.microsoft.com/en-us/azure/virtual-desktop/add-session-hosts-host-pool?tabs=portal%2Cgui&pivots=host-pool-standard#generate-a-registration-key
```

## 1.10.0 (2026-02-03)
* PR [#29](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/29) - Add VM power management via vm_power_action variable

```
Added vm_power_action variable to control VM power state (power_on, power_off, restart).
Action executes after extension operations complete. Requires Terraform >= 1.14.
```

## 1.9.0 (2025-09-19)
* PR [#27](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/27) - Remove deprecated param

```
Fix deprecated param
```

## 1.8.1 (2025-09-04)
* PR [#25](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/25) - No rename of network interface config

```
ip configuration cannot be renamed after creation
```

## 1.8.0 (2025-09-04)
* PR [#24](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/24) - Support osdisk

```
Support osdisk
```

## 1.7.8 (2025-06-29)
* PR [#23](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/23) - Update default sku to more modern hardware

```
Updates default vm sku to more modern tier
```

## 1.7.7 (2025-06-29)
* PR [#22](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/22) - Fix broken session registry host settings

```
The  file from /galleryartifacts/Configuration.zip does not contain the aadJoin flag causing issues, ref. https://rozemuller.com/how-to-join-azure-ad-automated/
Attempting the raw file from github instead.
```

## 1.7.6 (2025-06-28)
* PR [#21](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/21) - Use latest version of avd session host vm extension

```
Ensures that the latest configuration version is pulled. This increases the chances of the latest AVD agent being installed and will not need further updating.
Also bumps DSC extension to latest version
```

## 1.7.5 (2025-06-27)
* PR [#20](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/20) - Enable encryption by default

```
Enables host level encryption by default
```

## 1.7.4 (2025-05-26)
* PR [#19](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/19) - Support inputting disk_controller_type

```
- **Support v6 image skus**
```

## 1.7.3 (2025-04-15)
* PR [#18](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/18) - Remove attribute which is now read-only

```
Due to a breaking change in the Azure API the vm_agent_platform_updates_enabled field is now a Read-Only field that is controlled by the platform. Its value cannot be set, modified, or updated.

Remove the variable in the next major bump of the module.
```

## 1.7.2 (2025-01-27)
* PR [#15](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/15) - windows: update aad vm extension to v2

```
Updates vm extension to latest version
no answer given on why this is a major bump, but have not found issues yet.
```

## 1.7.1 (2024-11-22)
* PR [#17](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/17) - adds argument vm_agent_platform_updates_enabled

```
adds argument vm_agent_platform_updates_enabled and sets default to `true`
```

## 1.7.0 (2024-11-06)
* PR [#16](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/16) - windows: default to server 2025

```
Default new windows VMs to use windows 2025 azure edition
```

## 1.6.0 (2024-10-08)
* PR [#14](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/14) - change default values for patch related arguments

```
adds variables for:
- patch_assessment_mode
- hotpatching_enabled

changes defaults to align with Azure Update Manager configuration and policies
```

## 1.5.0 (2024-10-03)
* PR [#13](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/13) - adds support for changing os disk size on win vms

```
adds support for changing os disk size on win vms
```

## 1.4.0 (2024-09-10)
* PR [#12](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/12) - Change defaults for new Linux VMs

```
- **Change default algorithm to ED25519**
- **Default to ubuntu2404**
```

## 1.3.2 (2024-09-02)
* PR [#11](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/11) - Multi-repo update: Ensure terraform uses azurerm 4.0 provider

```
Preparation for 4.0 upgrade
```

## 1.3.1 (2024-08-29)
* PR [#10](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/10) - fixes hotpatching_enabled being set to true

```
fixes hotpatching_enabled being set to true when custom image is supplied and there are no changes to windows_distribution_name
```

## 1.3.0 (2024-08-14)
* PR [#9](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/9) - Support settings for vtpm and secure boot

```
- **Add settings for vtpm and secure boot**
- **Secure boot for new vms, ignore for existing**
- **Default to hotpatch edition of win server**
- **Enable hotpatch if hotpatch sku is used**
```

## 1.2.1 (2024-07-26)
* PR [#8](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/8) - nic: fix deprecated attributes

```
Removes attributes which will be removed in azurerm 4.0 provider
```

## 1.2.0 (2024-05-15)
* PR [#7](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/7) - Remove dependency on azapi

```
- Removes depdency on azapi provider
- Supports hibernation_enabled feature
- Adds placeholder for ubuntu24_04 image
```

## 1.1.0 (2024-02-15)
* PR [#6](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/6) - Support mdmid and azapi_vm

```
- AutoEnrolls Entra joined win10 and win11 devices to Intune
- Supports azapi_vm in case preview functionality is needed for testing
```

## 1.0.3 (2024-02-03)
* PR [#4](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/4) - avd: make aadJoin optional

```
Makes aadJoin attribute optional in order to support domain joined vs
```

## 1.0.2 (2024-01-30)
* PR [#3](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/3) - adds principle type to role assignment

```
- adds `principal_type` to `azurerm_role_assignment.role`
```

## 1.0.1 (2023-12-05)
* PR [#2](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/2) - Attempt fixing random_passwd logic

```
Logic is currently invalid, attempting a fix
```

## 1.0.0 (2023-11-30)
* PR [#1](https://github.com/miljodir/terraform-azurerm-virtual-machine/pull/1) - Add outline for v1 module

```
Create v1 tag for existing VM module
```