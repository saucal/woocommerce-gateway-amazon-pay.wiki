## Guides & Best Practices

* [WordPress Development Best Practices](https://href.li/?https://make.wordpress.org/core/handbook/best-practices/)
  * [WordPress Coding Standards](https://href.li/?https://developer.wordpress.org/coding-standards/wordpress-coding-standards/) ([PHP Code sniffer rules](https://href.li/?https://github.com/WordPress/WordPress-Coding-Standards))
  * [Inline Documentation Standards](https://href.li/?https://developer.wordpress.org/coding-standards/inline-documentation-standards/)
  * [Browser Support](https://href.li/?https://make.wordpress.org/core/handbook/best-practices/browser-support/)
* [Plugin Handbook](https://href.li/?https://developer.wordpress.org/plugins/)
  * [Internationalization](https://href.li/?https://developer.wordpress.org/plugins/internationalization/)
  * [Security](https://href.li/?https://developer.wordpress.org/plugins/security/)
  * [Privacy](https://href.li/?https://developer.wordpress.org/plugins/privacy/)
* [Plugin Directory Guidelines](https://href.li/?https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/)
* Core APIs
  * [WordPress](https://href.li/?https://make.wordpress.org/core/handbook/best-practices/core-apis/)
  * [WooCommerce](https://href.li/?https://woocommerce.github.io/code-reference/index.html)
  * [REST API](https://href.li/?https://woocommerce.github.io/woocommerce-rest-api-docs/#introduction)
  * [Developing using WooCommerce CRUD Objects](https://href.li/?https://docs.woocommerce.com/document/developing-using-woocommerce-crud-objects/)
* [WooCommerce Developer WIKI](https://href.li/?https://docs.woocommerce.com/document/woocommerce-developer-wiki/)
* [WooCommerce Developer Portal](https://href.li/?https://developer.woocommerce.com/)
  * [Extension Developer Guide](https://href.li/?https://developer.woocommerce.com/extension-developer-guide/)
  * [Testing Extensions And Maintaining Code Quality](https://href.li/?https://developer.woocommerce.com/testing-extensions-and-maintaining-quality-code/)
* Components
  * [WordPress](https://href.li/?https://www.npmjs.com/package/@wordpress/components)
  * [WooCommerce](https://href.li/?https://www.npmjs.com/package/@woocommerce/components)
* WooCommerce Admin
  * [Docs](https://href.li/?https://github.com/woocommerce/woocommerce-admin/tree/main/docs)
  * [Activity Panel / Inbox Notifications](https://href.li/?https://github.com/woocommerce/woocommerce-admin/blob/main/docs/examples/activity-panel-inbox.md)
  * [Remote Inbox Notifications](https://href.li/?https://github.com/woocommerce/woocommerce-admin/tree/main/src/RemoteInboxNotifications)
  * [Wiki](https://href.li/?https://github.com/woocommerce/woocommerce-admin/wiki)
* WooCommerce Blocks
  * [Handbook / Docs](https://href.li/?https://github.com/woocommerce/woocommerce-gutenberg-products-block/tree/trunk/docs)
* Action Scheduler
  * [Documentation](https://href.li/?https://actionscheduler.org/)
* Platform Authentication
  * [Jetpack Connection Package](https://href.li/?https://github.com/Automattic/jetpack-connection)
* Usage Tracking
  * [External facing information](https://href.li/?https://woocommerce.com/usage-tracking/)
  * [WooCommerce Tracker](https://href.li/?https://github.com/woocommerce/woocommerce/blob/trunk/includes/class-wc-tracker.php)
  * [WooCommerce Tracks](https://href.li/?https://github.com/woocommerce/woocommerce/blob/trunk/includes/tracks/class-wc-tracks.php)
  * [woocommerce/tracks package](https://href.li/?https://www.npmjs.com/package/@woocommerce/tracks)

## Use The Core APIs

Using the core APIs when developing for WordPress and WooCommerce is strongly encouraged because:

* Core APIs make building things easier by providing hooks, actions, filters, helper functions.
* WordPress does the “heavy lifting” for you (database calls, input validation, security, form building) so you don’t have to.
* Using core APIs helps ensure your code will be both backward-compatible and future-proof.
* The APIs allow seamless integration into wp-admin for plugin/theme options pages, inline help documentation, etc.

## Minimum Requirements / Compatibility

Aim for L-2 unless there are specific requirements needed.

As long as it’s clearly marked, and ideally handled properly (we don’t crash sites on older versions) setting the minimum level of support to newer versions is acceptable.
