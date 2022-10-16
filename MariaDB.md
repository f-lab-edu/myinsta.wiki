# MariaDB
## Data Type

### Numeric
* Numeric Data Type은 다음 세가지 옵션을 가질수 있다. Signed, Unsigned, Zerofill
* Range, 데이타 타입의 범위를 넘어서는 연산이 실행되면 strict_mode가 세팅 되어있다면 에러를 출력, 세팅 되어있지 않다면 해당 데이타 타입의 범위에 맞춘뒤 경고를 출력한다.
* https://mariadb.com/kb/en/numeric-data-type-overview/
* Auto_Increment, 자동 증가 옵션으로 선언된 변수는 데이터베이스가 1씩 증가 시킬수있다.
* https://mariadb.com/kb/en/auto_increment/
* 종류로는 TINYINT(INT1), BOOLEAN, SMALLINT(INT2), MEDIUMINT(INT3), INT(INTEGER,INT4), BIGINT(INT8), DECIMAL(DEC,NUMERIC,FIXED,NUMBER),FLOAT,DOUBLE(DOUBLEPRECISION),BIT,Floating-point Accuracy가 있다.
### String
### Date and Time
* DATETIME
날짜+시간의 조합으로 이루어진 데이터 타입, 
## 참고
* https://mariadb.com/kb/en/data-types/