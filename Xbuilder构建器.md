基本使用

Xcms的所有快速构建器都统一由Xbuilder来调用和处理，在使用前只需要引入Xbuilder即可方便的使用各种构建器。

1.引入Xbuilder<br/>
use app\common\builder\Xbuilder;

2.调用静态方法make和fetch渲染页面<br/>
use app\common\builder\Xbuilder;

//钩子管理<br/>
public function index()<br/>
{<br/>
    $pageSize = input('pagesize') ? input('pagesize') : Config('paginate.list_rows');<br/>
    $map = getFilters(input());<br/>
    $map['isdel'] = 1;<br/>
    $lists = Db('Hooks')->where($map)->order('id desc')->paginate($pageSize);<br/>
    $page = $lists->render();<br/>
    return Xbuilder::make('table')<br/>
        ->setTitle('钩子管理')<br/>
        ->setButtons('add,enable,disable,delete')<br/>
        ->setColumns(['name|名称', 'title|描述', 'plugin|标识', 'status|状态', 'sort|排序'])<br/>
        ->setFilters([<br/>
            ['status', '99|状态管理,0|禁用,1|启用']<br/>
        ])<br/>
        ->setOps('edit,del')<br/>
        ->setDatas($lists)<br/>
        ->setPages($page)<br/>
        ->fetch();<br/>
}<br/>