# COLLEGE TABLE  
{  
id  integer PRIMARY KEY Auto Increment [nextval('colleges_id_seq')]   
name  character varying(255)  
collegecode  character varying(100) UNIQUE NOT NULL   
email  character varying(255)  UNIQUE NOT NULL  
password  character varying(255)  
admin  text NULL [{}]  
}

