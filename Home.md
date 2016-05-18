* 诊所API 目录：
* 1.获取导航
* 2.获取文章列表
* 3.获取文章详情

****************************************************

## 1.获取导航
    Http协议地址：http://platform.fengdukeji.com/api/nav
    方法：GET
    传入参数：appid
    返回数据：
    格式：JSON
    result: 0 正常 1 appid错误
    备注：type值 1://固定页面 3://文章列表4://表单页 6://网页超链接，则会有link字段 7://电话，也会有link字段（内容是电话号码，调用拨打电话功能）  
    示例：
    {
     "result": 0,
     "data": [
        {
	  "id": "48",
	  "name": "院所介紹",
	  "icon": "http://platform.fengdukeji.com/assets/images/mobile/ysjs.png",
	  "type": "1"
	 },
	 {
	   "id": "112",
	   "name": "整達情報",
	   "icon": "http://platform.fengdukeji.com/assets/images/mobile/zdqb.png",
	   "type": "6",
	   "link": "http://www.psbeauty.com.tw/"
	  }
	]
  }
## 2.获取文章列表(type=3)
      Http协议地址：http://platform.fengdukeji.com/api/essaylist
      方法：GET
      传入参数：navid
      返回数据：
      格式：JSON
      result: 0 正常 1 navid错误
       示例：
    {
       "result": 0,
       "data": 
       [
          {
  	    "id": "38",
  	    "title": "新機登場預告-Ultherapy 極線音波拉提",
  	    "summary": "即將全新引進唯一通過美國FDA認可，採非侵入式拉提治療、無傷",
  	    "thumbnail": "http://platform.fengdukeji.com/uploads/image/20150510/20150510122713_40889.jpg"
          },
          {
  	    "id": "37",
  	    "title": "教您如何辨別肉毒桿菌素真偽",
  	    "summary": "肉毒桿菌素在醫美療程中非常普遍  但最近媒體報導坊間出現了非",
  	    "thumbnail": "http://platform.fengdukeji.com/uploads/image/20150510/20150510122713_40889.jpg"
          }
       ]
     }
## 3. 获取文章详情
    Http协议地址：http://platform.fengdukeji.com/api/essay
    方法：GET
    传入参数：essayid
    返回数据：
    格式：JSON
    result: 0 正常 1 essayid错误
    示例：
    {
       "result": 0,
       "data": 
         {
  	  "id": "38",
  	  "navid": "53",
  	  "title": "新機登場預告-Ultherapy 極線音波拉提",
  	  "summary": "即將全新引進唯一通過美國FDA認可，採非侵入式拉提治療、無傷",
  	  "text": "...",
  	  "thumbnail": "[{\"src\":\"\\/uploads\\/image\\/20150510\\/20150510122713_40889.jpg\"}]"
  	}
     }
## 4. 获取单篇文章(type=1)
    Http协议地址：http://platform.fengdukeji.com/api/content
    方法：GET
    传入参数：navid
    返回数据：
    格式：JSON
    result: 0 正常 1 navid错误
    示例：
    {
       "result": 0,
       "data": {
           "navid": "48",
           "text": "内容"
       }
    }
## 5.获取表单列表(type=4)
      Http协议地址：http://platform.fengdukeji.com/api/formlist
      方法：GET
      传入参数：navid
      返回数据：
      格式：JSON
      result: 0 正常 1 navid错误
       示例：
       {
         "result": 0,
         "data": [
             {
                 "id": "66",
                 "name": "姓名",
                 "type": "short"
             },
             {
                 "id": "67",
                 "name": "居住地",
                 "type": "short"
             },
             {
                 "id": "68",
                 "name": "年齡",
                "type": "short"
             },
             {
                 "id": "69",
                 "name": "聯絡方式",
                 "type": "short"
             },
             {
                 "id": "70",
                 "name": "想要諮詢的問題",
                 "type": "long"
             },
             {
                 "id": "71",
                 "name": "拍照",
                 "type": "image"
             }
         ]
     }
## 6.获取首页滚动图
        Http协议地址：http://platform.fengdukeji.com/api/sliderlist
        方法：GET
        传入参数：appid
        返回数据：
        格式：JSON
        result: 0 正常 1 appid错误
         示例：
  {
      "result": 0,
      "data": [
          {
              "src": "http://platform.fengdukeji.com/uploads/image/20150515/20150515180159_46493.jpg"
          },
          {
              "src": "http://platform.fengdukeji.com/uploads/image/20150509/20150509213203_77749.gif"
          },
          {
              "src": "http://platform.fengdukeji.com/uploads/image/20150509/20150509213216_53168.gif"
          }
      ]
  }
## 7.提交表单数据
      Http协议地址：http://platform.fengdukeji.com/api/formdata
      方法：POST
      传入参数：参数名：data(包含device和formdata)  
      格式：JSON
      示例：
       {
          "device": 1, //来自设备类型 0:网页 1:Android 2:IOS
          "formdata": [
            {
              "formid": 9,
              "value": "notice"
            },
            {
              "formid": 10,
              "value": "msg"
            }
          ]
        }
      返回数据：
      格式：JSON
      result: 0 正常 
       示例：
       {
         "result": 0
       }
## 如果需要上传图片  
      Http协议地址：http://platform.fengdukeji.com/api/uploadimg  
      传入参数：image  
      返回数据：格式：JSON  
      示例：
{  
    "code": true,  
    "message": "/uploads/image/20160518/20160518172727_18681.jpg"（服务器相对地址，可自行加上"http://platform.fengdukeji.com"）  
}  
## 8.检查新版本
      Http协议地址：http://platform.fengdukeji.com/api/update
      方法：GET
      传入参数：无
      返回数据：格式：XML
      示例：
       <?xml version="1.0" encoding="utf-8"?>
       <info>
         <version>1.0</version>
         <url>http://platform.fengdukeji.com/uploads/Cosmetology.apk</url>
         <description>检查到最新版本，请及时更新！</description>
       </info>
备注：   
“国际整形”底部和右侧菜单栏色值：#482752   
“艾寶莎”底部菜单栏色值：#D9B765；右侧菜单栏色值：#3E3C3C