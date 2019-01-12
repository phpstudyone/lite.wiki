## 新增数据表的model类操作
**1.users表建表语句**
``` sql
CREATE TABLE `bill_users` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `username` varchar(128) NOT NULL COMMENT '用户名',
  `sex` tinyint(2) unsigned NOT NULL DEFAULT '1' COMMENT '性别 1：男 2女',
  `openid` varchar(128) NOT NULL COMMENT '微信用户id',
  `last_login_longitude` varchar(128) NOT NULL COMMENT '最后一次登陆经度',
  `last_login_latitude` varchar(128) NOT NULL COMMENT '最后一次登陆维度',
  `last_login_time` int(10) unsigned NOT NULL COMMENT '最后一次登陆时间',
  `create_time` int(10) unsigned NOT NULL COMMENT '创建时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

```
**2.新建数据表的`model`类**
users表：新建`model`类如下：
``` php
<?php
namespace userModel;
use base\BaseModel;

/**
 * This is the model class for table "{{%users}}".
 *
 * @property string $id
 * @property integer $username
 * @property integer $sex
 * @property string $openid
 * @property string $last_login_longitude
 * @property string $last_login_latitude
 * @property integer $last_login_time
 * @property integer $create_time
 */
class Users extends BaseModel {

    public static function tableName(){
        return 'bill_users';
    }

    public function attributeLabels()
    {
        return [
              'id' => 'id',
              'username' => '用户名',
              'sex' => '',
              'openid' => '微信用户id',
              'last_login_longitude' => '最后一次登陆经度',
              'last_login_latitude' => '最后一次登陆维度',
              'last_login_time' => '最后一次登陆时间',
              'create_time' =>  '创建时间',
        ];
    }
}
```

**3.控制器中使用该model来保存数据:**
``` php
$userModel = new Users();
$userModel->username = '2222';
$userModel->create_time = time();
$userModel->openid = '1111';
$userModel->last_login_latitude = '23.3232';
$userModel->last_login_longitude = '117.356';
$userModel->last_login_time = time();
$userModel->save();
```
运行后可以返回 ture 或 false 表示成功或失败。
可以通过 
``` php
$userModel->lastInsertId;
```
 或者 
``` php
$userModel->getLastInsertId()
```
或者 `$userModel->id` 获取刚刚插入的 `id`

**4.通过model查找获取数据表的实例:**
``` php
$userModel = Users::find(['id'=>1]);
```
如果有多个符合条件的数组，则会返回一个对象数组

update url 某条数据
```php
$urlModel = Url::find(['id'=>1]);
$urlModel->url= 'www.baidu.com';
$urlModel->save();
```
