# Nomalization 정규화

## 정의
* RDBMS의 데이타 구조 설계시 중복을 최소화 시키는 작업.

## 제1정규화
* 테이블의 칼럼(열)은 하나의 값(Atomic value, 원자값)만 가질수 있다.
* 한번에 여러 사진을 등록할수있는 어플리케이션의 데이타 베이스의 테이블
![](https://user-images.githubusercontent.com/16884433/195377851-85ca8b40-d303-4375-8d50-bfcdecd60cec.png)
* 같이 등록되도록 바꾸었다.

## 제2정규화
* 만약 테이블의 기본키 (primary key)가 조합키( composite key )가 아닌 단일키 (sigle key)라면 2NF는 자연스럽게 만족된다.
* 하지만 기본키가 조합키로 되어있다면 제1정규화가 진행된 테이블이 함수종속을 만족하도록 테이블을 분해하여야 한다.
--------------------------------------------
| 이메일           | 닉네임     | 비밀번호       | 
--------------------------------------------
|asdf@gmail.com | BrightGuy | Asdfwer123# |

## 제3정규화
* 제2정규화가 진행된 테이블이 이행적 종속( transitive functional dependencies)을 가지지 않도록 하는것

## BCNF정규화
* 제3정규화가 진행된 테이블의 모든 결정자가 후보키가 되도록 하는것

# 참조
* https://en.wikipedia.org/wiki/Database_normalization
* https://limkydev.tistory.com/108
* https://mangkyu.tistory.com/110
* https://www.lifewire.com/transitive-dependency-1019760