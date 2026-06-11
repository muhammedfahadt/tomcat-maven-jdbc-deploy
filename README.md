# tomcat-maven-jdbc-deploy
Maven + Tomcat + MySQL auth = Deploy ✅



CREATE DATABASE IF NOT EXISTS tomcat_users;

USE tomcat_users;

CREATE TABLE users (
  user_name VARCHAR(15) NOT NULL PRIMARY KEY,
  user_pass VARCHAR(64) NOT NULL
);

CREATE TABLE user_roles (
  user_name VARCHAR(15) NOT NULL,
  role_name VARCHAR(64) NOT NULL,
  PRIMARY KEY (user_name, role_name)
);

INSERT INTO users VALUES ('admin', '123');

INSERT INTO user_roles VALUES ('admin', 'manager-gui');
INSERT INTO user_roles VALUES ('admin', 'manager-script');

SELECT * FROM users;
SELECT * FROM user_roles;
