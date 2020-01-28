1. Create a `SitemapCreater`
   * `$sitemap = new SitemapCreater(new DOMDocument('1.0', 'utf-8'), new PHPVariablesWrapper());`
1. Call the `create` method
   * `$sitemap->create(SitemapEntries $sitemapEntries, Path $path) : bool`
      - [SitemapEntries](https://github.com/ElektroDancer/Sitemap/wiki/SitemapEntries)
      - [Path](https://github.com/ElektroDancer/Sitemap/wiki/Path)