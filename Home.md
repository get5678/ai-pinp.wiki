# 接口文档

## user

#### 注册 ---> register 

* [ ] 用户注册

方式： post

参数
* phone：string
* password: string

返回值
* boolean

#### 登录 --->  login

* [ ] 用户登录

方式： post

参数
* phone: string
* password: string

返回值
```
    {
     userId: number;
     phone: string;
     name: string;
     avater: string;
     signature: string;
    }
```

#### 忘记密码  --- resetpass

* [ ] 用户忘记密码，使用手机号获取验证码重置密码

方式：post

参数
* phone
* userId

返回值
boolean

#### 修改用户信息  --- updateuser

* [ ] 用户更新信息，头像，昵称，手机号，简介，密码

方式：post

参数
* phone 
* userId *
* password
* avater
* signature

返回值
 boolean

#### 获取用户作品信息 --- getlist

* [ ] 用户获取自己上传的作品信息,包括喜欢的作品

方式： get

参数
* userId(如果没有，就返回所有作品)

返回值
```
   {
        own: [
             {
                workId: string,
                name: string,
                src: string
             },
             {
                workId: string,
                name: string,
                src: string
              }
            ],
        love: 
        [
             {
                 workId: string,
                name: string,
                src: string
             },
             {
                workId: string,
                name: string,
                src: string
              }
            ]
   }
```

#### 标记喜欢 --- signlove

* [ ] 用户对作品标记喜欢

方式：get

参数：
* userId: string
* workId: string

返回值
boolean


#### 上传作品 ---addwork

* [ ] 用户上传自己的作品到社区

方式：post

参数
* userId
* file *
* name

返回值：
boolean

#### 上传视频，生成图片 ？？？