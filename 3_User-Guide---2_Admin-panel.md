🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home) / [User Guide](https://github.com/MarechJ/hll_rcon_tool/wiki/1_Home#user-guide) / [Admin panel](https://github.com/MarechJ/hll_rcon_tool/wiki/3_User-Guide---2_Admin-panel)
***

## Menu
- [User Management](#user-management)
  - [Login to the CRCON admin interface](#login-to-the-crcon-admin-interface)
  - [Change default admin's password](#change-default-admins-password)
  - [Create a New User](#create-a-new-user)
  - [Providing Superuser and Staff Status](#providing-superuser-and-staff-status)
  - [Change Users Password](#change-users-password)
  - [Change Your Password](#change-your-password)

# User Management

## Login to the CRCON admin interface

> [!NOTE]  
> The CRCON admin interface can be reached from all over the world, in any web browser.  
> For example (replace `123.123.123.123` with your VPS IP) :  
> - ***Server 1*** : `http://123.123.123.123:8010/admin`  
> - ***Server 2*** : `http://123.123.123.123:8011/admin`  
> - ***Server 3*** : `http://123.123.123.123:8012/admin`

The credentials should not be the default (`admin`/`admin`), as they should have been changed during the installation process.

## Change default admin's password

1. Click on `Users`, then on `admin`.
2. Change the default admin password  
* You also can disable admin's account by unchecking the "Active" status,  
* Just make sure there's another user having `Superuser status` and `staff status` activated)
3. Click on the **SAVE** button

## Create a New User

1. Click on the `+Add` link.
> ![readme_admin_account_setup_1](https://github.com/user-attachments/assets/22491507-b1e0-4b33-a3bf-5a6654944502)

2. Fill out the `Add User` form  
* Don't forget to enter the user's Steam ID (see image below) : it will be used by CRCON to identify this user as an admin.
> ![readme_admin_account_setup_2](https://github.com/user-attachments/assets/f66fdb42-4222-4708-96f4-3a57ad328da7)

3. Click on the `SAVE` link and you'll end up on the following page: 
> ![readme_admin_account_setup_3](https://github.com/user-attachments/assets/b134c8f7-ca2a-4a25-8fa5-0a08e07b4745)

> [!NOTE] 
> Please note that users won't be allowed to change their password by themselves unless you check `staff status`.

## Providing Superuser and Staff Status
1. Click on the `Users` link.
2. Scroll down to Permissions
   1. Check the `Superuser status` box
   2. Check the `Staff status` box
3. Click `Save`

## Change Users Password
To change the password of a user, click on its name, then on this link (see image below).
> ![readme_admin_account_setup_4](https://github.com/user-attachments/assets/8193b3ec-0427-42b3-960c-f8bfa4ddfabd)

## Change Your Password
You also can change *your* current password using the dedicated link (top-right red square below) :  
> ![readme_admin_password_1](https://github.com/user-attachments/assets/0f0bbf70-b6f4-423d-a9d1-e501805dc4f6)