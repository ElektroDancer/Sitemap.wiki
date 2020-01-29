1. Create a `SitemapCreater`
   * `$sitemap = new SitemapCreater(new DOMDocument('1.0', 'utf-8'), new PHPVariablesWrapper());`
      - [SitemapCreater](https://github.com/ElektroDancer/Sitemap/wiki/SitemapCreater)
1. Create a `SitemapEntries`
   * `$sitemapEntries = SitemapEntries::fromArray([$sitemapEntry]);`
      - [SitemapEntries](https://github.com/ElektroDancer/Sitemap/wiki/SitemapEntries)
1. Create a `Path`
   * `$path = Path::fromString('sitemap.xml');`
      - [Path](https://github.com/ElektroDancer/Sitemap/wiki/Path)
1. Call the `create` method
   * `$sitemap->create($sitemapEntries, $path);`
      - [SitemapCreater](https://github.com/ElektroDancer/Sitemap/wiki/SitemapCreater)