1. Create a `SitemapCreater`
   * `$sitemap = new SitemapCreater(new DOMDocument('1.0', 'utf-8'), new PHPVariablesWrapper());`
1. create a `SitemapEntries`
   * `$sitemapEntries = SitemapEntries::fromArray([$sitemapEntry]);`
1. create a `Path`
   * `$path = Path::fromString('sitemap.xml');`
1. Call the `create` method
   * `$sitemap->create($sitemapEntries, $path);`