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

<hr>
> Execute insert

```
await conn.execute(`INSERT INTO USERS(FIRST_NAME, LAST_NAME, ID_CARD, MOBILE, AGENCY) VALUES(:v1, :v2, :v3, :v4, :v5)`,
{v1:first_name, v2:last_name, v3:id_card, v4:mobile, v5:agency},
{autoCommit:true})
```
