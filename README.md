# Theme ROC

A Moodle theme developed for ROC learning environments,
based on the standard Moodle Boost theme.

## Plugin information

| Property | Value |
| --- | --- |
| Organisation | [Spring Instituut](https://www.springinstituut.nl) |
| Original author | Peter Meint Heida |
| Plugin type | Theme |
| Component | theme_roc |
| Directory | theme/roc |
| Release | 2.1 |
| Plugin version | 2026121000 |
| Parent theme | Boost |
| License | GNU GPL v3 or later |

## Release history

| Release | Date | Description |
| --- | --- | --- |
| 2.1 | December 2026 | Improved custom activity icon selection |
| 2.0 | September 2023 | New theme based on Boost for Moodle 4.1 |
| 1.1 | September 2021 | Updated activity icon handling |
| 1.0 | June 2021 | Initial release |

## Release notes

### Version 2.1 - 2026121000

Fixed incorrect or missing custom activity icons in the
context header of individual activity pages.

Changes:

- Match activity tags against exact icon filenames.
- Support PNG and SVG custom icons.
- Select the first matching custom icon.
- Check whether the custom icon directory exists and is readable.
- Fall back to the standard Moodle activity icon when no
  matching custom icon is available.
- Preserve functional activity tags used by other plugins,
  including SC and PO assessment-related tags.

This update does not modify activity tags, course data,
assessment functionality or the Moodle database schema.

No Moodle core modifications are required.

### Version 2.0 - 2023090501

New implementation based on the Boost theme for Moodle 4.1.

### Version 1.1 - 2021090301

Added handling of the introduction tag for activity icons.

## Custom activity icons

Custom icons are supplied by the ROC2023 course format:

    course/format/roc2023/pix/

An activity tag must exactly match an available icon
filename, excluding its file extension.

Functional tags without matching icon files are ignored
by the theme's activity icon selection logic.

## Installation and upgrade

1. Back up the existing Moodle installation.
2. Place the theme files in the Moodle theme/roc directory.
3. Check the plugin dependencies defined in version.php.
4. Complete the Moodle upgrade procedure.
5. Purge Moodle caches.
6. Verify navigation, activity icons and existing functionality.

Test updates in a suitable test environment before
deploying to production.

## License

Released under the GNU General Public License,
version 3 or later.

https://www.gnu.org/licenses/gpl-3.0.html
