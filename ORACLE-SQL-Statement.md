> สร้าง TABLE
```
CREATE TABLE table-name(
  column-name1 datatype(size) NOT NULL, 
  column-name2 datatype(size) NOT NULL 
);
```
<hr>

> สร้าง SEQUENCE นับเลข AUTO
```
CREATE SEQUENCE name_seq
  START WITH number
  INCREMENT BY number
  CACHE number;
```
<hr>

> เชื่อม SEQUENCE นับเลขเข้ากับ COLUMN
```
UPDATE table-name
  SET column-name = name_seq.nextval;
```
<hr>

> เพิ่ม PRIMARY KEY
```
ALTER TABLE table-name
  ADD CONSTRAINT pk_name PRIMARY KEY(column-name);
```
<hr>

> สร้าง TRIGGER เพิ่มข้อมูลใน COLUMN SEQUENCE AUTO เวลา INSERT ข้อมูลใหม่
```
CREATE OR REPLACE TRIGGER trg_table-name_column-name
  BEFOR INSERT ON table-name
  FOR EACH ROW
BEGIN
  :new.column-name := name_seq.nextval;
END;
```

<hr>

> เพิ่มข้อมูลลง TABLE
```
INSERT INTO "database"."column" (column-name, column-name) 
VALUES ('value for column 1', 'value for column 2')
```

<hr>

> เพิ่มข้อมูลลง TABLE TIMESTAMP + เวลา
```
INSERT INTO OTP(OTP,START_DATE,END_DATE) 
VALUES('123456',CURRENT_TIMESTAMP,CURRENT_TIMESTAMP+interval '15' minute)
```