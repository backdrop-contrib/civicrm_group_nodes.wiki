Welcome to the Civicrm Group Nodes wiki!

## Administration screen
 - Configuration > CiviCRM > CiviCRM Group Nodes (**admin/config/civicrm/civicrm_group_nodes**)

## Configuration

When you configure a synchronization rule, you can select a CiviCRM group to sync to a Backdrop content type. You can select an existing content type, but you may wish to first create a custom content type just for this purpose, since this module will automatically create, publish, and unpublish nodes of this type. 

When a content type is selected, this module attaches a special contact reference field to the content type, which is used to make the connection between the CiviCRM contact and the Backdrop node. Adjusting this value manually has not been deeply tested and may have unexpected results.