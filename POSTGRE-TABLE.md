# COLLEGE TABLE  
CREATE TABLE colleges (  
  id SERIAL PRIMARY KEY,   
  name VARCHAR(255) NOT NULL,   
  collegeCode VARCHAR(100) UNIQUE NOT NULL,   
  email VARCHAR(255) UNIQUE NOT NULL,   
  password VARCHAR(255) NOT NULL,   
  admin TEXT[] DEFAULT '{}'   
);


# STUDENTS TABLE  
CREATE TABLE students (   
    id SERIAL PRIMARY KEY,    
    collegeId INT NOT NULL REFERENCES colleges(id) ON DELETE CASCADE,   
    name VARCHAR(255) NOT NULL,    
    email VARCHAR(255) UNIQUE NOT NULL,   
    password VARCHAR(255) NOT NULL,   
    address TEXT,   
    startSessionYear INT NOT NULL,  
    dob DATE NOT NULL   
);

