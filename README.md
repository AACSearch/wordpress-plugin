# AACSearch WordPress Plugin

WordPress plugin for AACSearch - Add intelligent search to your WordPress site.

## 🚀 Features

- **Replace WordPress Search**: Seamlessly replace default WordPress search
- **AI-Powered Results**: Intelligent search with semantic understanding
- **Visual Search Builder**: Drag-and-drop search interface customization
- **Real-Time Indexing**: Automatic content synchronization
- **Advanced Filters**: Custom taxonomies, post types, and meta field filtering
- **Analytics Dashboard**: Built-in search analytics and insights
- **SEO Optimized**: Search-friendly URLs and structured data

## 📦 Installation

### From WordPress Admin

1. Go to **Plugins** → **Add New**
2. Search for "**AACSearch**"
3. Click **Install Now** and then **Activate**

### Manual Installation

1. Download the plugin from [WordPress.org](https://wordpress.org/plugins/aacsearch)
2. Upload to `/wp-content/plugins/aacsearch/`
3. Activate through the **Plugins** menu

### Via WP-CLI

```bash
wp plugin install aacsearch --activate
```

## 🛠 Quick Setup

1. **Get API Key**: Sign up at [AACSearch.com](https://aacsearch.com)
2. **Configure Plugin**: Go to **Settings** → **AACSearch**
3. **Enter API Key**: Add your AACSearch API key
4. **Index Content**: Click "**Sync All Content**" to index your site
5. **Customize Search**: Use the visual builder to design your search interface

## ⚙️ Configuration

### Basic Settings

Navigate to **Settings** → **AACSearch**:

```php
// Required Settings
API Key: your-api-key-here
Organization ID: your-org-id (optional)

// Content Settings
Index Post Types: [Posts, Pages, Custom Post Types]
Index Taxonomies: [Categories, Tags, Custom Taxonomies]
Index Custom Fields: Enable/Disable
Index Comments: Enable/Disable

// Search Settings
Replace WordPress Search: Enable/Disable
Search Results Per Page: 20
Enable Autocomplete: Enable/Disable
Enable Filters: Enable/Disable
```

### Advanced Configuration

```php
// wp-config.php
define('AACSEARCH_API_KEY', 'your-api-key');
define('AACSEARCH_ORG_ID', 'your-org-id');
define('AACSEARCH_DEBUG', true);

// Custom index name
define('AACSEARCH_INDEX_NAME', 'my-wordpress-site');
```

## 🎨 Customization

### Search Form Shortcode

```php
// Basic search form
[aacsearch_form]

// Customized search form
[aacsearch_form 
  placeholder="Search our site..." 
  show_filters="true" 
  show_categories="true"
  button_text="Find It"
  style="modern"
]
```

### Search Results Shortcode

```php
// Display search results
[aacsearch_results]

// Customized results
[aacsearch_results 
  posts_per_page="15" 
  show_excerpts="true" 
  show_thumbnails="true"
  show_post_type="true"
  layout="grid"
]
```

### Widget

Add the **AACSearch Widget** to your sidebar:
- **Widget Title**: Custom title for the search widget
- **Placeholder Text**: Search input placeholder
- **Show Filters**: Enable category/tag filters
- **Show Popular Searches**: Display trending searches

### Theme Integration

Replace your theme's search form:

```php
// In your theme's searchform.php
<?php if (function_exists('aacsearch_form')) : ?>
  <?php aacsearch_form(); ?>
<?php else : ?>
  <!-- Fallback to default WordPress search -->
  <form role="search" method="get" action="<?php echo home_url('/'); ?>">
    <input type="search" name="s" placeholder="Search...">
    <button type="submit">Search</button>
  </form>
<?php endif; ?>
```

### Custom Search Results Page

Create `search-aacsearch.php` in your theme:

```php
<?php get_header(); ?>

<div class="search-results">
  <h1>Search Results for: <?php echo get_search_query(); ?></h1>
  
  <?php if (function_exists('aacsearch_results')) : ?>
    <?php aacsearch_results(); ?>
  <?php else : ?>
    <!-- Fallback to WordPress search -->
    <?php get_template_part('template-parts/search-results'); ?>
  <?php endif; ?>
</div>

<?php get_footer(); ?>
```

## 🔧 Developer Features

### Hooks & Filters

```php
// Modify search query before sending to AACSearch
add_filter('aacsearch_query', function($query) {
  // Add custom logic
  return $query;
});

// Customize search results
add_filter('aacsearch_results', function($results) {
  // Process results
  return $results;
});

// Custom indexing data
add_filter('aacsearch_index_post_data', function($data, $post) {
  $data['custom_field'] = get_post_meta($post->ID, 'my_field', true);
  return $data;
}, 10, 2);

// Exclude posts from indexing
add_filter('aacsearch_should_index_post', function($should_index, $post) {
  // Skip private posts
  if (get_post_meta($post->ID, 'private_post', true)) {
    return false;
  }
  return $should_index;
}, 10, 2);
```

### REST API Endpoints

```php
// Search endpoint
GET /wp-json/aacsearch/v1/search?q=query&limit=20

// Index status
GET /wp-json/aacsearch/v1/index/status

// Trigger re-index
POST /wp-json/aacsearch/v1/index/rebuild
```

### Custom Post Type Support

```php
// Register custom post type with AACSearch support
register_post_type('product', array(
  'public' => true,
  'aacsearch_searchable' => true, // Enable AACSearch indexing
  'aacsearch_fields' => array(    // Custom fields to index
    'price',
    'sku',
    'product_category'
  )
));
```

## 📊 Analytics & Monitoring

### Built-in Analytics

Access detailed search analytics in **AACSearch** → **Analytics**:

- **Search Volume**: Daily/weekly/monthly search statistics
- **Popular Queries**: Most searched terms
- **Click-Through Rates**: Result click performance
- **Zero Results**: Queries with no results
- **Performance Metrics**: Search response times

### Google Analytics Integration

```php
// Enable GA4 tracking
add_action('wp_head', function() {
  if (function_exists('aacsearch_ga_tracking')) {
    aacsearch_ga_tracking();
  }
});
```

## 🔄 Content Synchronization

### Automatic Sync

Content is automatically synchronized when:
- Posts are published, updated, or deleted
- Categories/tags are modified
- Custom fields are updated

### Manual Sync

```php
// Sync all content
wp aacsearch sync-all

// Sync specific post types
wp aacsearch sync --post_type=product

// Sync specific posts
wp aacsearch sync --post_ids=123,456,789
```

### Bulk Operations

```php
// Re-index everything
wp aacsearch reindex

// Clear index and rebuild
wp aacsearch reset-index

// Check sync status
wp aacsearch status
```

## 🛠 Troubleshooting

### Common Issues

**Search not working?**
1. Verify API key in settings
2. Check if content is indexed (Settings → AACSearch → Status)
3. Ensure WordPress search is replaced in settings

**Content not appearing in results?**
1. Check if post type is enabled for indexing
2. Verify post is published (not draft/private)
3. Run manual sync: WP-CLI `wp aacsearch sync`

**Slow search results?**
1. Check internet connection
2. Reduce results per page
3. Contact AACSearch support for API limits

### Debug Mode

```php
// Enable debug logging
define('AACSEARCH_DEBUG', true);

// Check logs
tail -f wp-content/debug.log | grep AACSearch
```

### System Requirements

- WordPress 5.0+
- PHP 7.4+
- cURL extension
- JSON extension
- At least 256MB RAM

## 🔗 Links

- [📚 Documentation](https://docs.aacsearch.com/wordpress)
- [🌐 AACSearch Platform](https://aacsearch.com)
- [💬 Support Forum](https://wordpress.org/support/plugin/aacsearch/)
- [🐛 Report Issues](https://github.com/AACSearch/wordpress-plugin/issues)

## 📄 License

GPL v2 or later © [AACSearch](https://github.com/AACSearch)