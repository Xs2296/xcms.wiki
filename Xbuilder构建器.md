基本使用

Xcms的所有快速构建器都统一由Xbuilder来调用和处理，在使用前只需要引入Xbuilder即可方便的使用各种构建器。

1.引入ZBuilder
use app\common\builder\Xbuilder;

2.调用静态方法make和fetch渲染页面
use app\common\builder\Xbuilder;

//钩子管理
public function index()
{
    $pageSize = input('pagesize') ? input('pagesize') : Config('paginate.list_rows');
    $map = getFilters(input());
    $map['isdel'] = 1;
    $lists = Db('Hooks')->where($map)->order('id desc')->paginate($pageSize);
    $page = $lists->render();
    return Xbuilder::make('table')
        ->setTitle('钩子管理')
        ->setButtons('add,enable,disable,delete')
        ->setColumns(['name|名称', 'title|描述', 'plugin|标识', 'status|状态', 'sort|排序'])
        ->setFilters([
            ['status', '99|状态管理,0|禁用,1|启用']
        ])
        ->setOps('edit,del')
        ->setDatas($lists)
        ->setPages($page)
        ->fetch();
}