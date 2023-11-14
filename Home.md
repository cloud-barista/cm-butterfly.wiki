Welcome to the cm-butterfly wiki!

how to install

git clone https://github.com/cloud-barista/cm-butterfly

touch yarn.lock

npm install
yarm install

edit .env
  -> spider server address
  -> tumblebug server address

edit database.yml
  -> database address
  -> database user/pw

buffalo db migrate up 
  -> generation tables

buffalo dev

http://localhost:3000 
