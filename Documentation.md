# Documentation

In this page, you will learn how to use tmdb lib and useful tips to extend it.

# Table of contents
1. [Getting a TMDB instance](#getting-a-tmdb-instance)
2. [Movie](#movie)
3. [TV Show](#tv-show)
4. [Collection](#collection)
5. [People](#people)
6. [Company](#company)
7. [Authentication](#authentication)
8. [Media Helper](#media-helper)

## Getting a TMDB instance<a name="getting-a-tmdb-instance"></a> 

`TMDB` is the main class of the library.
It has two dependencies :
- a API key from [The Movie DataBase website](https://www.themoviedb.org/)
- a `Psr\Log\LoggerInterface` instance to write logs

### Using the Factory

It is the easiest way to load TMDB

```php
<?php
require 'vendor/autoload.php';

use VfacTmdb\Factory;

$tmdb = Factory::create()->getTmdb('your_api_key');
```

### In a Slim application

If your application is built with [Slim](https://www.slimframework.com/), you can add TMDB in your dependencies and inject Slim's [Monolog](https://seldaek.github.io/monolog/) instance into it.
Just add this in `dependencies.php`

```php
$container['tmdb'] = function ($c) {
    $api_key = $c->get('settings')['tmdb']['api_key'];
    $tmdb = new \vfalies\tmdb\Tmdb($api_key, $c->logger);
}
```

In this example, API key is declared in `settings.php`

```php
return [
    'settings' = [
        'tmdb' = [
            'api_key' = 'your_api_key';
        ]
    ]
];
```

### Do it yourself

Convenient if you need too inject your own dependencies. In the example below, we inject [Monolog](https://seldaek.github.io/monolog/) configured to write logs on standards output.

```php
<?php
require 'vendor/autoload.php';

use VfacTmdb\Tmdb;
use Monolog\Logger;
use Monolog\Handler\StreamHandler;

$logger = new Logger('default', [new StreamHandler('php://stdout')])

$tmdb = Tmdb('your_api_key', $logger);
```

## Movie<a name="movie"></a>

### Search a movie

```php
$search    = new Search($tmdb);
$responses = $search->movie('star wars');
```

The search returns [`Generator`](http://php.net/manual/en/class.generator.php) object of [`Result\Movie`](/public/docs/tmdb/class-VfacTmdb.Results.Movie.html) object.

[See demo](/projects/tmdb/demo/search-movie)

### Get a movie

```php
$item  = new Item($tmdb);
$movie = $item->getMovie($movie_id);

echo $movie->getTitle();
```

The getter returns a [`Movie`](/public/docs/tmdb/class-VfacTmdb.Items.Movie.html) object.

[See demo](/projects/tmdb/demo/get-movie-details)

## TV Show<a name="tv-show"></a>

### Search a TV Show

```php
$search    = new Search($tmdb);
$responses = $search->tvshow('game of thrones');
```

The search returns [`Generator`](http://php.net/manual/en/class.generator.php) object of [`Result\TVShow`](/public/docs/tmdb/class-VfacTmdb.Results.TVShow.html) object.

[See demo](/projects/tmdb/demo/search-tvshow)

### Get a TV Show

```php
$item   = new Item($tmdb);
$tvshow = $item->getTVShow($tvshow_id);

echo $tvshow->getTitle();
```

The getter returns a [`TVShow`](/public/docs/tmdb/class-VfacTmdb.Items.TVShow.html) object.

[See demo](/projects/tmdb/demo/search-tvshow_details)

### Get a TV Season

```php
$item     = new Item($tmdb);
$tvseason = $item->getTVSeason($tvshow_id, $season_number);

echo $tvseason->getName();
```

The getter returns a [`TVSeason`](/public/docs/tmdb/class-VfacTmdb.Items.TVSeason.html) object.

### Get a TV Episode

```php
$item      = new Item($tmdb);
$tvepisode = $item->getTVEpisode($tvshow_id, $season_number, $episode_number);

echo $tvepisode->getName();
```

The getter returns a [`TVEpisode`](/public/docs/tmdb/class-VfacTmdb.Items.TVEpisode.html) object.

## Collection<a name="collection"></a>

### Search a Collection

```php
$search    = new Search($tmdb);
$responses = $search->collection('alien');
```

The search returns [`Generator`](http://php.net/manual/en/class.generator.php) object of [`Result\Collection`](/public/docs/tmdb/class-VfacTmdb.Results.Collection.html) object.

[See demo](/projects/tmdb/demo/search-collection)

### Get a Collection

```php
$item       = new Item($tmdb);
$collection = $item->getCollection($collection_id);

echo $collection->getName();
```

The getter returns a [`Collection`](/public/docs/tmdb/class-VfacTmdb.Items.Collection.html) object.

[See demo](/projects/tmdb/demo/get-collection-details)

## People<a name="people"></a>

### Search a People

```php
$search    = new Search($tmdb);
$responses = $search->people('alec baldwin');
```

The search returns [`Generator`](http://php.net/manual/en/class.generator.php) object of [`Result\People`](/public/docs/tmdb/class-VfacTmdb.Results.People.html) object.

[See demo](/projects/tmdb/demo/search-people)

### Get a People

```php
$item   = new Item($tmdb);
$people = $item->getPeople($people_id);

echo $people->getName();
```

The getter returns a [`People`](/public/docs/tmdb/class-VfacTmdb.Items.People.html) object.

[See demo](/projects/tmdb/demo/get-people-details)

## Company<a name="company"></a>

### Search a company

```php
$search    = new Search($tmdb);
$responses = $search->company('lucasfilms');
```

The search returns [`Generator`](http://php.net/manual/en/class.generator.php) object of `Result\Company` object.

[See demo](/projects/tmdb/demo/search-company)

### Get a Company

```php
$item   = new Item($tmdb);
$company = $item->getCompany($company_id);

echo $company->getName();
```

The getter returns a [`Company`](/public/docs/tmdb/class-VfacTmdb.Results.Company.html) object.

[See demo](/projects/tmdb/demo/get-company-details)

## Authentication<a name="authentication"></a>

The connection to your account is in 3 steps: 

- Getting a request token
- Connection to TMDb website
- Create a session

### Getting a request token

```php
$tmdb = Factory::create()->getTmdb('your_api_key');

$Auth = new Auth($tmdb);
echo $Auth->getRequestToken();
```

### Connect to TMDb website

```php
$tmdb = Factory::create()->getTmdb('your_api_key');

$Auth = new Auth($tmdb);
$Auth->connect($_POST['request_token']);
```

This call redirect the page to TMDb website login page for identification and authorisations. By default, after the connection, the user stay on TMDb website. To redirect to your website after the connection, use the following code: 

```php
$tmdb = Factory::create()->getTmdb('your_api_key');

$Auth = new Auth($tmdb);
$Auth->connect($_POST['request_token'], 'http://your_url');
```

### Create a session

To use all account methods, we must use a valid session.

```php
$tmdb = Factory::create()->getTmdb('62dfe9839b8937e595e325a4144702ad');

$Auth = new Auth($tmdb);
echo $Auth->createSession($_POST['request_token']);
```

## Media Helper<a name="media-helper"></a>

All media informations delivered by the library are relative pathfile.

To get a valid media URL, use the `Media` class to generate the URL and check the media size

```php
$media = new Media($tmdb);
$url = $media->getPosterUrl('/AbJBXaVPrdXROwb8KmgWUPU2XJX.jpg');
```

The following type of media are supported :
- Backdrop
- Poster
- Logo
- Profile
- Still
