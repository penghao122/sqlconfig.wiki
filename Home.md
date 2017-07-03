Welcome to the sqlconfig wiki!

使用Freemarker+ spring jdbc完全替换iBatis

     <sql-query name="update">
       <sql>
           <![CDATA[
			   UPDATE document_db 
			   
			   SET
				     <#if systemCode??> 
				     	system_code='${systemCode}'  ,
					 </#if> 		   		
				     <#if updateUser??> 
				     	update_user='${updateUser}'  ,
					 </#if> 		   		
		   		
				     <#if id??> 
				     	id='${id}'  ,
					 </#if> 		   		
			   		
				     <#if orderFlag??> 
				     	order_flag='${orderFlag}'  ,
					 </#if> 		   		
				     <#if systemDesp??> 
				     	system_desp='${systemDesp}'  ,
					 </#if> 		   		
				     <#if systemName??> 
				     	system_name='${systemName}'  ,
					 </#if> 		   		
		   		
			   	update_time = now()        	
		        WHERE 1=1  <#include 'documentDbCondition'/>
                ]]>
         </sql>
     </sql-query>
     
     <sql-query name="delete">
       	 <sql>
	         <![CDATA[
	     			DELETE FROM document_db WHERE 1=1  <#include 'documentDbCondition'/>
	     	  ]]>
         </sql>
     </sql-query>
     
          
      <sql-query name="getDocumentDb">
       	 <sql>
	         <![CDATA[
	     			SELECT * FROM document_db WHERE 
	     			1=1 <#include 'documentDbCondition'/> 
	     			
	     			order by order_flag
	     			
	     			limit ${page},${rows}
	     	  ]]>
         </sql>
     </sql-query>