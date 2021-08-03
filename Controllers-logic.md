This library was intended to be use as collection of structure files with required logic. However you can cover controllers of your MVC framework with it. Therefore it will have dual usage.

**Take this as a example.**

- We have API endpoint for Deepr and two controllers Movies and Movie
- Interface IController serve as showcase. Usually frameworks are requiring something similar to know this class is controller.
- You can call Deepr endpoint to get
  - collection of movies
  - count of movies
  - movie by title
  - movie properties: _id, title, released, tagline
- You can directly access url <project>/movie/The%20Matrix

```php
<?php
namespace controllers;
class Deepr extends \Deepr\components\Collection implements IController
{
    /**
     * @var string
     */
    public $movies = Movies::class;

    /**
     * Deepr API endpoint
     * @route /deepr
     */
    public function index()
    {
        try {
            $deepr = new \Deepr\Deepr();
            $result = $deepr->invokeQuery($this, json_decode(file_get_contents('php://input'), true), [
                $deepr::OPTION_SV_NS => "\\controllers\\"
            ]);
            header('Content-Type: application/json');
            echo json_encode($result);
        } catch (\Exception $e) {
            http_response_code(400);
            echo $e->getMessage();
        }
    }
}
```

```php
<?php
namespace controllers;
class Movies extends \Deepr\components\Collection implements IController, \Deepr\components\ILoadable
{
    /**
     * Deepr call
     * <pre>
     * {
     *   "movies": {
     *     "count": true
     *   }
     * }
     * </pre>
     *
     * @var int
     */
    public $count;

    public function __construct()
    {
        $this->count = Database::getMoviesCount();
    }

    /** Get collection
     *
     * Deepr call
     * <pre>
     * {
     *   "movies": {
     *     "[]": [],
     *     "_id": true,
     *     "title": true
     *   }
     * }
     * </pre>
     * @param int $offset
     * @param int|null $length
     * @return \Deepr\components\Collection
     */
    public function load(int $offset, ?int $length): \Deepr\components\Collection
    {
        $items = new \Deepr\components\Collection();
        foreach (array_slice(Database::getMovies(), $offset, $length) as $row) {
            $movie = new Movie();
            $movie->_id = $row['_id'];
            $movie->title = $row['title'];
            $movie->released = $row['released'];
            $movie->tagline = $row['tagline'];
            $items->add($movie);
        }
        return $items;
    }
}
```

```php
<?php
namespace controllers;
class Movie extends \Deepr\components\Collection implements IController
{
    public $_id;
    public $title;
    public $released;
    public $tagline;

    /**
     * Framework method to render website
     */
    public function render()
    {
        header('Content-Type: application/json');
        echo json_encode($this);
    }

    /**
     * Get movie by title
     *
     * Deepr call
     * <pre>
     * {
     *   "<=": { "_type": "Movie" },
     *   "byTitle": {
     *     "()": ["The Matrix"],
     *     "_id": true,
     *     "released": true
     *   }
     * }
     * </pre>
     *
     * However you can still call it with defined route
     *
     * @route /movie/%s
     * @param string $title
     * @return Movie
     */
    public function byTitle(string $title): Movie
    {
        $row = Database::getMovieByTitle(urldecode($title));
        if (!empty($row)) {
            $this->_id = $row['_id'];
            $this->title = $row['title'];
            $this->released = $row['released'];
            $this->tagline = $row['tagline'];
        }
        return $this;
    }
}
```