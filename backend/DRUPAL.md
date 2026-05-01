#drupalCore #contrib

taxonomies = categorieën in drupal 

https://ddev.readthedocs.io/en/latest/users/quickstart/#drupal

1. ddev config 
	1. volg de stappen let op druppal is nog niet geinstaleerd met de command ddev config
2. ddev start
3. ddev composer create drupal/recommended-project:^11
	1. creeert index file
	2. ddev voor composer create zorg ervoor dat we meerdere versies kunnen instaleren omdat we dit vitueel runnen 
4. ddev composer create drupal/recommended-project:^11
	1. insteleerd druppal
	2. create pakt ook alles uit require niet
5. ddev composer require drush/drush
6. ddev drush site:install --account-name=admin --account-pass=admin -y
	1. insteleert db configuratie 
7. ddev drush uli 
	1. logt in als admin
	2. geeft een url in de terminal klik erop en je bent ingelogd

content om paginas aant te maken
structure om 