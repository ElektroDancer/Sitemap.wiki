`SitemapEntries` is a value object that stores `SitemapEntry` in an array.

## Methods
### fromArray
To create the value object. The constructor checks if it is an array containing [SitemapEntry](https://github.com/ElektroDancer/Sitemap/wiki/SitemapEntry) objects and throws an `InvalidArgumentException` if an error occurs.  
`fromArray (mixed $value) : SitemapEntries`
### getValue
Returns the array.  
`getValue () : array`