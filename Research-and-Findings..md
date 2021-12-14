## This page contains all the research and findings done by the contributors.

## 10th December 2021 (Friday).
### Ruturaj - 
* Researched about alternate ways to pull updates in feature branch from the newly updated master branch.
  * Referred this document : [here.](https://stackoverflow.com/questions/20101994/git-pull-from-master-into-the-development-branch/20103414)

### Libbna ~ 
 * RnD on how to add a placeholder in a search input field in drupal.
    - https://www.drupal.org/forum/support/module-development-and-code-questions/2014-01-28/editing-adding-placeholder-to-search -->  
    - https://drupal.stackexchange.com/questions/207628/how-can-i-change-the-search-form-placeholder-value/253292 
    - the above links are helpful in achieving to add placeholder in search field. To be more specific, add this function in your THEME.theme file `function yourtheme_form_search_block_form_alter(&$form, &$form_state) {`
      `$form['keys']['#attributes']['placeholder'][] = t('enter the terms you wish to search for');`
    `} `. 

### Vivek - 
* Researched on defining regions
  * https://www.w3.org/WAI/tutorials/page-structure/regions/

## 14th December 2021 (Tuesday).
### Ruturaj -
* Researched on rendering image in search result page.
* Went through some modules like [Search API Page](https://www.drupal.org/project/search_api_page) .
* Finally, was able to render image via overriding search-result.html.twig file.