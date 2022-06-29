> DATABASE CONFIG (File:config.js)
```
 module.exports = {
    user : "HELPDESK",
    password : "1234567",
    connectString : "(DESCRIPTION   =  (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.13.138)(PORT = 1521))(CONNECT_DATA = (SID = orcl)) )",
    waitForConnections: true,
    poolMin:0,
    poolMax:5,
    poolTimeout: 300,
};
```

<hr>

> SELECT DATA (File: oracledb.js)
```
const oracledb = require("oracledb")
const config = require("./config")
async function run(){
    const pool = await oracledb.createPool(config)
    const conn = await pool.getConnection()
    try{
        const result = await conn.execute("SELECT * FROM USERS",[],{outFormat: oracledb.OBJECT});
        console.log(result.rows)
    }catch(err){
        console.log(err)
    }finally{
        conn.close();
    }
}

run()
```