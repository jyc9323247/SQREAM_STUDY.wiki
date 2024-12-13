CREATE  ROLE  jeon  ;

GRANT  LOGIN  TO  jeon;

GRANT  PASSWORD  'password' to jeon;

GRANT  CONNECT  ON  DATABASE  master to jeon;

GRANT USAGE ON SERVICE sqream TO jeon;