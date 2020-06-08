<pre>
declare (strict_types = 1);

namespace Controllers;

use Models\BlogModel;
use Models\ViewModel;
/**
 * Blog Controller
 */
class BlogController
{
    /**
     * @var BlogModel
     */
    protected $blogModel;

    protected $homeUrl = '/';


    public function __construct($blogModel)
    {
        $this->blogModel = $blogModel;
        $this->homeUrl = $homeUrl = $_SERVER['REQUEST_SCHEME'] . '://' . $_SERVER['HTTP_HOST'];
    }

    /**
     * index
     */
    public function indexAction()
    {
        $view = new ViewModel();
        $view->setTemplate('Index');

        $postResults = $this->blogModel->getAllPosts();
        $view->assign('postResults', $postResults);

        return $view->render();
    }

    /**
     * addPost
     */
    public function addPostAction()
    {
        $view = new ViewModel();
        $view->setTemplate('Add');

        if (isset($_POST['title']) && !empty($_POST['title']) && isset($_POST['body']) && !empty($_POST['body'])) {
            $post['title'] = $_POST['title'];
            $post['body'] = $_POST['body'];
            $this->blogModel->addPost($post);

            header('Location:'. $this->homeUrl);
        }

        return $view->render();
    }

    /**
     * @param mixed $param
     * editPost
     */
    public function editPostAction($param)
    {
        $view = new ViewModel();
        $view->setTemplate('Edit');

        if (isset($param) && !empty($param)) {
            $id = (int) $param;

            if(!isset($_POST['submit'])) {
                $postResult = $this->blogModel->getPostById($id);
                $view->assign('postResult', $postResult);

                return $view->render();
            }

            if (isset($_POST['title']) && !empty($_POST['title']) && isset($_POST['body']) && !empty($_POST['body'])) {
                $post['title'] = $_POST['title'];
                $post['body'] = $_POST['body'];
                $this->blogModel->updatePost($id, $post);
            }

        }

        header('Location:'. $this->homeUrl);
    }

    /**
     * deletePost
     *
     * @param array $param
     */
    public function deletePostAction($param)
    {
        if (isset($param) && !empty($param)) {
            $postId = (int)$params;
            $this->blogModel->deletePost($postId);
        }

        header('Location:'. $this->homeUrl);
    }
}

</pre>