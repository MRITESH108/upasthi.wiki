# COLLEGE TABLE  
CREATE TABLE colleges (  
  id SERIAL PRIMARY KEY,   
  name VARCHAR(255) NOT NULL,   
  collegeCode VARCHAR(100) UNIQUE NOT NULL,   
  email VARCHAR(255) UNIQUE NOT NULL,   
  password VARCHAR(255) NOT NULL,   
  admin TEXT[] DEFAULT '{}'   
);

