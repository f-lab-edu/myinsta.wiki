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
* 문자열과 바이너리 스트링을 저장하는데 표현하는데 사용되는 데이터 타입으로, 캐릭터-셋을 사용하는 문자열을 표현하는데 사용 하는 CHAR , TEXT등이 있고, 바이너리 파일을 표현하는데 사용하는 Binary, BLOB등이 있다.
### Date and Time
* DATETIME
날짜+시간의 조합으로 이루어진 데이터 타입, 'YYYY-MM-DD HH:MM:SS.ffffff'의 형식을 가지며 1000-01-01 00:00:00.000000 ~ 9999-12-31 23:59:59.999999의 범위를 가진다. 사용시 지역시간을 자동으로 변환해주지 않으므로 직접 세팅 해줘야한다. 만일 일광절약시간을 사용하지 않는 지역시를사용할경우 MariaDB는 정확하지 않은 시간을 가질수있다.
* TIMESTAMP
형식은 YYYY-MM-DD HH:MM:SS.ffffff로 DATETIME과 같다. 사용시 row가 추가되거나 업데이트되는 순간의 시간이 자동으로 저장된다. 즉, 사용자가 직접 값을 삽입하는게 아닌 MariaDB가 자동으로 삽입하는 데이터이다. '1970-01-01 00:00:01' ([UTC](https://mariadb.com/kb/en/coordinated-universal-time/)) and '2038-01-19 03:14:07' ([UTC](https://mariadb.com/kb/en/coordinated-universal-time/)).의 범위를 갖는다. 지역시는 자동으로 UTC로 저장이 되며 데이터를 불러올때 사용지역의 지역시로 자동 변환되어 불러온다.
## 참고
* https://mariadb.com/kb/en/data-types/