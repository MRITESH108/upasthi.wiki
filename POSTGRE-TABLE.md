# COLLEGE TABLE  
CREATE TABLE colleges (  
  id SERIAL PRIMARY KEY,   
  name VARCHAR(255) NOT NULL,   
  collegeCode VARCHAR(100) UNIQUE NOT NULL,   
  email VARCHAR(255) UNIQUE NOT NULL,   
  password VARCHAR(255) NOT NULL,     
);   

# ADMIN TABLE   
CREATE TABLE admins (   
    id SERIAL PRIMARY KEY,   
    name VARCHAR(255) NOT NULL,    
    email VARCHAR(255) UNIQUE NOT NULL,    
    password VARCHAR(255) NOT NULL,     
    address TEXT,    
    collegeId INTEGER NOT NULL REFERENCES colleges(id) ON DELETE CASCADE,    
    collegeCode VARCHAR(100) NOT NULL,    
    created_at TIMESTAMP DEFAULT NOW()    
);   


# STUDENTS TABLE    
CREATE TABLE students(   
  id SERIAL PRIMARY KEY,    
  collegeId INT NOT NULL REFERENCES colleges(id) ON DELETE CASCADE,       
  name VARCHAR(255) NOT NULL,       
  email VARCHAR(255) UNIQUE NOT NULL,     
  password VARCHAR(255) NOT NULL,     
  address TEXT,    
  startSessionYear INT NOT NULL,    
  dob DATE NOT NULL,         
);       


# ATTENDANCE TABLE     
CREATE TABLE attendance_records (    
  id SERIAL PRIMARY KEY,    
  college_id INTEGER NOT NULL REFERENCES colleges(id) ON DELETE CASCADE,     
  student_id INTEGER NOT NULL REFERENCES students(id) ON DELETE CASCADE,     
  record_date DATE NOT NULL,      
  status VARCHAR(20) DEFAULT 'absent' CHECK (status IN ('pending', 'present', 'absent')),    
  marked_at TIMESTAMP DEFAULT NOW(),         
  updated_by INTEGER REFERENCES admins(id),        
  UNIQUE(college_id, student_id, record_date)     
);      


# DAILY CODES   
CREATE TABLE daily_codes (    
  id SERIAL PRIMARY KEY,    
  college_id INTEGER NOT NULL REFERENCES colleges(id) ON DELETE CASCADE,     
  code VARCHAR(10) NOT NULL UNIQUE,     
  generated_at TIMESTAMP DEFAULT NOW(),          
  expires_at TIMESTAMP NOT NULL,         
  created_by INTEGER REFERENCES colleges(id) ON DELETE SET NULL,       
  UNIQUE(college_id, generated_at)      
);        