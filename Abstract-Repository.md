Provide useful methods in the following list.

**You should inject your model and then use it.**

* all($columns = ['*'])
* create($attributes)
* update($id, array $attributes, array $options = [])
* updateBy($column, $value, array $attributes = [], array $options = [])
* first($columns = ['*'])
* firstBy($column, $value, $columns = ['*'])
* find($id, $columns = ['*'])
* findBy($column, $value, $columns = ['*'])
* get($columns = ['*'])
* getBy($column, $value, $columns = ['*'])
* destroy($ids)
* destroyBy($column, $value)
* paginate($perPage = null, $columns = ['*'], $pageName = 'page', $page = null)
* paginateBy($column, $value, $perPage = null, $columns = ['*'], $pageName = 'page', $page = null)