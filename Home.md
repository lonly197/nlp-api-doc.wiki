1.	接口列表

1.1.	命名实体识别接口
1.1.1.	接口名称：ner
   
1.1.2.	输入参数
字段	类型	必填	说明
text	string	Y	

1.1.3.	输出参数
字段	类型	说明
entities	list	
      word	string	
      type	int	1:人名 2：地名 3：机构名
result	object	
      code	int	0 成功，非零为错误代码
      msg	string	

1.1.4.	协议样例
输入参数：{text : “”}
输出参数:
{
 entities : [ {word:””,type:1} , {word:””,type:1} ],
 result : {code : 0 , msg : “”}
}

1.2.	分词接口

1.2.1.	接口名称：segword
   
1.2.2.	输入参数
字段	类型	必填	说明
text	string	Y	

1.2.3.	输出参数
字段	类型	说明
words	list	
      word	string	
      type	string	
result	object	
      code	int	0 成功，非零为错误代码
      msg	string	

1.2.4.	协议样例
输入参数：{text : “”}
输出参数:
{
 entities : [ {word:””,type:1} , {word:””,type:1} ],
 result : {code : 0 , msg : “”}
}

1.3.	关键词提取接口

1.3.1.	接口名称：keywords
   
1.3.2.	输入参数
字段	类型	必填	说明
text	string	Y	

1.3.3.	输出参数
字段	类型	说明
keywords	list	
      keyword	string	
      score	double	
result	object	
      code	int	0 成功，非零为错误代码
      msg	string	

1.3.4.	协议样例
输入参数：{text : “”}
输出参数:
{
 keywords: [ {keyword:””,score:0.124} , {keyword:””,score:0.324} ],
 result : {code : 0 , msg : “”}
}

1.4.	文本分类接口

1.4.1.	接口名称：classify
   
1.4.2.	输入参数
字段	类型	必填	说明
text	string	Y	

1.4.3.	输出参数
字段	类型	说明
className	string	
result	object	
      code	int	0 成功，非零为错误代码
      msg	string	

1.4.4.	协议样例
输入参数：{text : “”}
输出参数:
{
 className: “”,
 result : {code : 0 , msg : “”}
}



2.	错误代码
错误代码	错误类型	描述
999	服务故障	服务故障
1001	拒绝访问	
1002	请求过期	
2001	请求参数不符合要求	
		


