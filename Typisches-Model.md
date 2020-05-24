<pre>
<?php

namespace Models;

use \PDO;

/**
 * Album Model
 */
class AlbumModel
{
    protected $db;

    public function __construct($pdo)
    {
        $this->db = $pdo;
    }

    /**
     * Get all albums from db
     *
     * @return array
     */
    public function getAllAlbums()
    {
        $stmt = $this->db->prepare("SELECT * FROM albums ORDER BY id DESC");
        $stmt->execute();
        $result = $stmt->fetchAll(PDO::FETCH_ASSOC);

        $albumsArray =[];

        foreach ($result as $row) {
            $albumsArray[] = [
                'id' => $row['id'],
                'title' => $row['title'],
                'author' => $row['author'],
                'created_at' => $row['created_at']
            ];
        }

        return $albumsArray;
    }

    /**
     * Get album for given id
     *
     * @param integer $id
     * @return array
     */
    public function getAlbumById($id)
    {
        $idToFetch = (int) $id;

        try {
            $stmt = $this->db->prepare("SELECT * FROM albums WHERE id = ?");
            $stmt->execute([$idToFetch]);
            $result = $stmt->fetch(PDO::FETCH_ASSOC);

            return $result;
        } catch (\Throwable $e) {
            echo "Captured Throwable: " . $e->getMessage() . PHP_EOL;
        }

    }

    /**
     * Add new album
     *
     * @param array $album
     * @return mixed
     */
    public function addAlbum($album)
    {
        $title = $album['title'];
        $author = $album['author'];

        $data = [$title, $author, time()];

        try {
            $stmt = $this->db->prepare("INSERT into albums (title, author, created_at) VALUES (?, ?, ?)");
            $stmt->execute($data);
        } catch (\Throwable $e) {
            echo "Captured Throwable: " . $e->getMessage() . PHP_EOL;
        }
    }

    /**
     * update album
     *
     * @param int $id
     * @param array $album
     * @return void
     */
    public function updateAlbum($id, $album)
    {
        $title = $album['title'];
        $author = $album['author'];

        $data = [$title, $author, $id];

        try {
            $stmt = $this->db->prepare("UPDATE albums SET title=?, author=? WHERE id=?");
            $stmt->execute($data);
        } catch (\Throwable $e) {
            echo "Captured Throwable: " . $e->getMessage() . PHP_EOL;
        }
    }

    /**
     * delete album
     *
     * @param int $id
     * @return void
     */
    public function deleteAlbum($id)
    {
        $idToDelete = (int) $id;

        try {
            $stmt = $this->db->prepare("DELETE FROM albums WHERE id = ?");
            $stmt->execute([$idToDelete]);
        } catch (\Throwable $e) {
            echo "Captured Throwable: " . $e->getMessage() . PHP_EOL;
        }
    }
}

</pre>