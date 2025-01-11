HLStatsx does not appear to be optimised for search engine crawling.<br>
<br>
Example: a single game on a low population server with ~400 players resulted in Google indexing 207,000 pages due to query strings used to sort tables.<br>
<br>
Some meta tags have been added to this theme been added to help reduce this load ( ref [#62](https://github.com/DNA-styx/HLStatsX-Windmill-Theme/issues/62) & [commit](https://github.com/DNA-styx/HLStatsX-Windmill-Theme/commit/9c3b2164fb157a8b47472e9f666844fd7d0c5eb0), but I recommend using a robots.txt both to reduce the load on your SQL server when a search engine crawls your site and also to increase the 'usefulness' of search engine results.<br>
<br>
Feedback and improvements welcome on this subject.
<br>

```
User-agent: *
    Disallow: /*?*maps_sort=*
    Disallow: /*?*maps_sortorder=*
    Disallow: /*?*obj_sort=*
    Disallow: /*?*obj_sortorder=*
    Disallow: /*?*ppa_sort=*
    Disallow: /*?*ppa_sortorder=*
    Disallow: /*?*playerkills_page=*
    Disallow: /*?*playerkills_sort=*
    Disallow: /*?*playerkills_sortorder=*
    Disallow: /*?*roles_sort=*
    Disallow: /*?*roles_sortorder=*
    Disallow: /*?*server_sort=*
    Disallow: /*?*server_sortorder=*
    Disallow: /*?*teams_sort=*
    Disallow: /*?*teams_sortorder=*
    Disallow: /*?*weap_sort=*
    Disallow: /*?*weap_sortorder=* 
	
    Disallow: /ingame.php 
    Disallow: /show_graph.php 
    Disallow: /sig.php
    Disallow: /trend_graph.php
    Disallow: /assets/ 
    Disallow: /css/
    Disallow: /hlstatsimg/
    Disallow: /includes/ 
    Disallow: /styles/
    Disallow: /updater/
```