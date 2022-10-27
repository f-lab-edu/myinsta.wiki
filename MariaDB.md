# Storage Engine
* 데이터베이스에서 데이터를 어떠한 방식으로 저장하고 접근할 지에 대한 기능을 제공
* 스토리지 엔진에 따라 성능, 안정성, 트랜젝션 제공유무의 차이점이 있다.

# Storage Engine종류
* MariaDB에서 사용자가 사용할수 있는 Storage Engine에는 여러가지 종류가 있지만, 그중 default로 사용되는 Stroage Engine InnoDB와 MyISAM에 대하여 알아보도록 하겠다.

# MyISAM
* MyISAM은 MySQL 3.23 부터 기본으로 사용되던 Storage Engine으로 5.5버전에서 InnoDB가 그 자리를 차지 하기 전까지 사용되었다.

# MyISAM 특징
1. non-transactional
* non-transactional, transaction을 지원하지 않는다. transaction을 지원 하지 않는다는것은, ACID를 지키기 위한, rollback, commit등을 하지 않는다. 즉, 결과가 오류여도 이미 데이터 베이스에 반영이 된다.
2. forein key 미지원
3. FULLTEXT index
* FULLTEXT index는 칼럼중 CHAR, VARCHAR, TEXT로 생성된 칼럽에 만들어 지는데 해당칼럼의 일부로도 원하는 데이터를 검색할수있다.
4. table locking
* row locking이 아니라 table locking을 사용한다. 때문에 성능상의 이슈가 있다고 한다. 테이블의 내용이 사용되는동안 테이블에 접근 불가능.
5. key buffer를 지원한다.
6. Concurrent inserts를 지원한다.

# InnoDB 특징
1. 최대 1017개의 칼럼만 가능
2. Transactional 하다.
3. Tablespaces를 지원한다.
* InnoDB는 테이블을 디스크의 tablespace라고 부르는 데이터 파일에 쓰기를 한다.
* 각각의 tablespace는 하나 또는 그 이상의 InnoDB 테이블들을 가질수있다.
4. Foreign key를 지원한다.
5. Row locking을 한다.

# 두가지 Storage Engine 비교
* 무결성을 위해 transaction을 사용하는 InnoDB는 MyISAM에 비해 안정성이 높다고 할수있다.
* 자동 롤백을 지원하는 InnoDB 그리고 수동 롤백을 하여야 하는 MyISAM.
* table locking을 사용 하는 MyISAM은 한 테이블 정보를 여러사람이 읽어오는 작업이 많은 형태에 잘 어울리고, row locking을 사용 하는 InnoDB는 여러 사람이 한 테이블에 동시에 수정을 하는 작업이 많은 서버에 잘 어울린다.

# MVCC multi-version concurrency control
* 데이터베이스에서 동시성을 위해 사용하는 방법
* 버전이라는 이릅에서 보이듯이 특정 시점의 상태를 일컫는 Snapshot을 사용, 변경전 데이터 상태, 후 상태, 완료 상태등의 여러 버전의 상태를 가지게 된다는 의미이다.
* InnoDB는 이러한 정보들을 Rollback Segment라고 부르는 자료구조안의 Undo Tablespace에 저장하며 이를 이용하여 rollback을 수행한다.
* InnoDB는 이 Rollback Segment의 정보들을 이용하여 Consistent read를 수행한다.
* InnoDB는 non-locking consistent read를 수행하는데, 기본 옵션의 InnoDB는 현재 수행중인 transaction은 다른 concurrent transaction의 결과를 반영할수없다. 하지만 TRANSACTION WITH CONSISTENT SANPSHOT모드를 사용하면 sanpshot의 정보가 각 concurrent transaction들에게 반영되어 서로 공유가 된다. 이를 Multi-version concurrency control이라고 InnoDB reference에서는 말하고있다.
* 또한, 이 Rollback Segment의 Undo log들은 2가지로 나뉘는데 insert & Update undo log로 나뉜다. 
* insert log는 transaction rollback에만 사용되며 transaction commit후 버려진다.
* Update undo log는 consistent read에 사용되며, 더이상 참조중인 sanpshot에 변화가 일어나지 않으면 버려진다.



# Data Type
## 옵션
### 1. AUTO_INCREMENT
* numeric 타입에 붙어 데이터 베이스에서 자동으로 증가 시켜주도록 하는 옵션
* https://mariadb.com/docs/sql/features/constraints/xpand/auto-increment/
* https://mariadb.com/kb/en/auto_increment/
### 2. FOREIGN KEY
* 다른 테이블의 참조를 위해 보관하는키.
* 선언 전에 키 데이터 컬럼을 만들어 주고 선언하여야 한다. (Error Code: 1072, Key Column "key_name" dosn't exist in table. 에러 발생원인)

## Numeric
* Numeric Data Type은 다음 세가지 옵션을 가질수 있다. Signed, Unsigned, Zerofill
* Range, 데이타 타입의 범위를 넘어서는 연산이 실행되면 strict_mode가 세팅 되어있다면 에러를 출력, 세팅 되어있지 않다면 해당 데이타 타입의 범위에 맞춘뒤 경고를 출력한다.
* https://mariadb.com/kb/en/numeric-data-type-overview/
* Auto_Increment, 자동 증가 옵션으로 선언된 변수는 데이터베이스가 1씩 증가 시킬수있다.
* https://mariadb.com/kb/en/auto_increment/
* 종류로는 TINYINT(INT1), BOOLEAN, SMALLINT(INT2), MEDIUMINT(INT3), INT(INTEGER,INT4), BIGINT(INT8), DECIMAL(DEC,NUMERIC,FIXED,NUMBER),FLOAT,DOUBLE(DOUBLEPRECISION),BIT,Floating-point Accuracy가 있다.

### 1. bigint[(N)] [signed|unsigned|zerofill]
* https://mariadb.com/kb/en/bigint/
* 범위 : signed -9223372036854775808 - 9223372036854775807. unsigned 0 - 18446744073709551615.
* 가질수있는 특성 NOT NULL AUTO_INCREMENT UNIQUE

## String
1. VARCHAR(N)
* https://mariadb.com/kb/en/varchar/
* N : 0~65,532
* UTF-8의 경우 한글자에 3바이트를소비하여 최대 21,844의 길이를 가질수있다.

2. TEXT

3. VARCHAR vs TEXT
* VARCHAR는 fully index 가능, TEXT는 정의된 길이만큼만 index가능
* TEXT나 BLOB를 사용하는 SELECT는 결과를 저장할 임시 테이블이 디스크에 생성되게 한다. ( memory storage enging 대신 Aria storage engine을 사용하기 떄문 )

* 문자열과 바이너리 스트링을 저장하는데 표현하는데 사용되는 데이터 타입으로, 캐릭터-셋을 사용하는 문자열을 표현하는데 사용 하는 CHAR , TEXT등이 있고, 바이너리 파일을 표현하는데 사용하는 Binary, BLOB등이 있다.

## Date and Time
* DATETIME
날짜+시간의 조합으로 이루어진 데이터 타입, 'YYYY-MM-DD HH:MM:SS.ffffff'의 형식을 가지며 1000-01-01 00:00:00.000000 ~ 9999-12-31 23:59:59.999999의 범위를 가진다. 사용시 지역시간을 자동으로 변환해주지 않으므로 직접 세팅 해줘야한다. 만일 일광절약시간을 사용하지 않는 지역시를사용할경우 MariaDB는 정확하지 않은 시간을 가질수있다.
* TIMESTAMP
형식은 YYYY-MM-DD HH:MM:SS.ffffff로 DATETIME과 같다. 사용시 row가 추가되거나 업데이트되는 순간의 시간이 자동으로 저장된다. 즉, 사용자가 직접 값을 삽입하는게 아닌 MariaDB가 자동으로 삽입하는 데이터이다. '1970-01-01 00:00:01' ([UTC](https://mariadb.com/kb/en/coordinated-universal-time/)) and '2038-01-19 03:14:07' ([UTC](https://mariadb.com/kb/en/coordinated-universal-time/)).의 범위를 갖는다. 지역시는 자동으로 UTC로 저장이 되며 데이터를 불러올때 사용지역의 지역시로 자동 변환되어 불러온다.

# 참고
* https://mariadb.com/kb/en/data-types/
* https://thefif19wlsvy.tistory.com/m/26
* https://dev.mysql.com/doc/refman/8.0/en/storage-engines.html
* https://www.mongodb.com/docs/manual/core/storage-engines/
* https://mariadb.com/kb/en/innodb/
* https://mariadb.com/kb/en/myisam-storage-engine/
* https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html
* https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-tablespaces.html
* https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html