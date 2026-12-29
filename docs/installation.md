# Installation

TreeK Pro is installed as a Joomla package.

## Requirements

TreeK 4 Free and Pro support Kunena 7.1.1, 7.1.2 and 7.1.3, with the Joomla and PHP versions required by the respective Kunena version.

An internet connection is required during installation to download the matching TreeK template files from treek.support. Reinstall TreeK after updating Kunena.

## Install TreeK Pro

TreeK Pro requests may include up to two website URLs. These URLs are used to manage paid downloads, update access, and support records.

1. Get the TreeK Pro package from the developer.
2. In Joomla Administrator, open **System -> Install -> Extensions**.
3. Upload and install the TreeK Pro package ZIP.
4. In **Extensions: Manage**, enable the **Treek - Add-on for Kunena Forum** plugin.
5. Open **Kunena -> Templates** and activate the TreeK template.

## After Installation

In Kunena's **Recent Topics** tab, the **Replies** number is clickable, including when a topic has no replies. Clicking this number opens the topic's post tree.

On phones and tablets, tap the reply count to open the tree. It appears before the topic title on narrow screens and in the **Replies** column after the title on wider screens.

If you have already entered a topic, you can access the post tree by clicking the tree icon located in the header of each post.

The settings window closes after 15 seconds of inactivity by default. Reopen it with **⚙ (Settings)**.

## Updating

Install the new package over the old one using Joomla extension installer. User
settings are preserved.

If Kunena is updated, install or update TreeK Pro again after the Kunena update.
Kunena updates can replace files that TreeK patches during installation.

For Joomla updates, enter your **Download Key** in **System → Update Sites → TreeK Pro Updates**. Current TreeK Pro 4 packages automatically include the licensed site address in the update request. The key must correspond to this site.

## Troubleshooting

If the tree does not open:

- confirm that the TreeK AJAX plugin is enabled;
- confirm that Kunena is installed and working;
- clear Joomla and browser cache;
- check whether the current Kunena template is TreeK.
### AJAX Diagnostics

If the tree still does not open, enable **Debug AJAX log** in the **Treek -
Add-on for Kunena Forum** plugin settings. Then open a Kunena topic and click
the TreeK icon once to reproduce the problem.

TreeK writes AJAX diagnostics to:

```text
administrator/logs/treek_ajax.php
```

If your Joomla log folder has been changed, use the path shown in **System ->
Global Configuration -> System -> Path to Log Folder**.

The `treek_install.php` file is only the installation/update log. It is not the
AJAX diagnostic log.

After testing, disable **Debug AJAX log** again.
