for others if need

for creating a blog 

create file on 

`cc-content/themes/cicool/views/blog.php`


```php
<?= get_header(); ?>

<body id="page-top" style="margin-top: 50px;">

    <?= get_navigation(); ?>

<div class="row">
		<div class="col-xs-12 col-sm-12 col-md-8 col-lg-8 col-lg-offset-2 col-md-offset-2">
			<?php foreach ($blogs as $blog): ?>
				<div class="box box-solid">
					<div class="box-header with-border">
						<h3><a href="<?php echo site_url('blog/detail/' . $blog->link . '/' . $blog->id) ?>" title="<?php echo $blog->title ?>"><?php echo $blog->title ?></a></h3>
						<div style="font-size: 10pt" class="row">
							<div class="col-xs-12 col-sm-6 col-md-6 col-lg-6">
								<p><i class="fa fa-analog"></i><?php echo $blog->created_at ?></p>
							</div>
						</div>
					</div>
					<div class="box-body">
						<section>
							<?php echo strlen($blog->content) > 50 ? substr($blog->content, 0, 200) . '...' : $blog->content ?>
						</section>
						<section>
							<p>Created by</p>
						</section>
					</div>
				</div>
			<?php endforeach ?>
			<?php echo $pagination ?>
		</div>
	</div>

<?= get_footer(); ?>
```


`cc-content/themes/cicool/views/blog_detail.php`

```php
<?= get_header(); ?>
<body id="page-top" style="margin-top: 50px;">
    <?= get_navigation(); ?>
    <div class="container">
        <div class="col-md-12">
            <h1><?= $blog->title; ?></h1>
            <hr>
            <p>
                <?= $blog->content; ?>
            </p>
        </div>

    </div>
        <?= get_footer(); ?>
    </div>
</body>
```


`application/controllers/Blog.php`


```php
<?php

defined('BASEPATH') OR exit('No direct script access allowed');



/**

*| --------------------------------------------------------------------------

*| Blog Controller

*| --------------------------------------------------------------------------

*| For default controller

*|

*/

class Blog extends Front

{

	

	

	/**

	* Index blog

	*

	*/

	public function index($offset = 0)

	{

		$this->load->model('model_blog');

		$filter = $this->input->get('q');
		$field 	= $this->input->get('f');

		$this->data['blogs'] = $this->model_blog->get($filter, $field, 15, $offset);
		$this->data['blog_counts'] = $this->model_blog->count_all($filter, $field);

		$config = [
			'base_url'     => 'blog/index/',
			'total_rows'   => $this->model_blog->count_all($filter, $field),
			'per_page'     => 10,
			'uri_segment'  => 3,
		];
		$this->data['pagination'] = $this->pagination($config);

		$this->template->build('blog', $this->data);

	}



	/**

	* Index blog

	*

	*/

	public function landing()

	{
		$this->load->model('model_blog');

		$blog_id = get_option('landing_blog_id', 1);

		$blog = $this->model_blog->find($blog_id);
		if ($blog) {

			$this->detail($blog->link);

		}

	}



	/**

	* Detail blog

	*

	* @var String $slug

	*/

	public function detail($slug)

	{

		$this->load->model('model_blog');
		$blog = $this->model_blog->get_blog_by_slug($slug);
	
		if (!$blog) {
		   show_404();
		}

		$this->template->build('blog_detail', ['blog' => $blog]);
		
	}

}





/* End of file Blog.php */

/* Location: ./application/controllers/blog.php */

```




`application/models/Model_blog.php`


```php
<?php
defined('BASEPATH') OR exit('No direct script access allowed');

class Model_blog extends MY_Model {

	private $primary_key 	= 'id';
	private $table_name 	= 'blog';
	private $field_search 	= ['image', 'title', 'link', 'category', 'created_at'];

	public function __construct()
	{
		$config = array(
			'primary_key' 	=> $this->primary_key,
		 	'table_name' 	=> $this->table_name,
		 	'field_search' 	=> $this->field_search,
		 );

		parent::__construct($config);
	}

	public function count_all($q = null, $field = null)
	{
		$iterasi = 1;
        $num = count($this->field_search);
        $where = NULL;
        $q = $this->scurity($q);
		$field = $this->scurity($field);

        if (empty($field)) {
	        foreach ($this->field_search as $field) {
	            if ($iterasi == 1) {
	                $where .= "blog.".$field . " LIKE '%" . $q . "%' ";
	            } else {
	                $where .= "OR " . "blog.".$field . " LIKE '%" . $q . "%' ";
	            }
	            $iterasi++;
	        }

	        $where = '('.$where.')';
        } else {
        	$where .= "(" . "blog.".$field . " LIKE '%" . $q . "%' )";
        }

		$this->join_avaiable();
        $this->db->where($where);
		$query = $this->db->get($this->table_name);

		return $query->num_rows();
	}

	public function get($q = null, $field = null, $limit = 0, $offset = 0, $select_field = [])
	{
		$iterasi = 1;
        $num = count($this->field_search);
        $where = NULL;
        $q = $this->scurity($q);
		$field = $this->scurity($field);

        if (empty($field)) {
	        foreach ($this->field_search as $field) {
	            if ($iterasi == 1) {
	                $where .= "blog.".$field . " LIKE '%" . $q . "%' ";
	            } else {
	                $where .= "OR " . "blog.".$field . " LIKE '%" . $q . "%' ";
	            }
	            $iterasi++;
	        }

	        $where = '('.$where.')';
        } else {
        	$where .= "(" . "blog.".$field . " LIKE '%" . $q . "%' )";
        }

        if (is_array($select_field) AND count($select_field)) {
        	$this->db->select($select_field);
        }
		
		$this->join_avaiable();
        $this->db->where($where);
        $this->db->limit($limit, $offset);
        $this->db->order_by('blog.'.$this->primary_key, "DESC");
		$query = $this->db->get($this->table_name);

		return $query->result();
	}

	public function join_avaiable() {

		$this->db->join('blog_category', 'blog_category.category_id = blog.category', 'LEFT');
	    	
    	return $this;
	}
	
	public function get_blog_by_slug($slug = null) {
		$this->db->where('link', $slug);
		$query = $this->db->get($this->table_name);

		return $query->row();
	} 

}

/* End of file Model_blog.php */
/* Location: ./application/models/Model_blog.php */
```

for managing blog content you can build with crud generator 