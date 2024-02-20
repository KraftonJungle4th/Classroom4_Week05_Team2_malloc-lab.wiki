# 개요
크래프톤 정글 4기 5주차 2조의 공부 기록용 위키에 오신 것을 환영합니다!

이 위키는 정글 커리큘럼의 5주차에 진행되는 학습 내용을 저희 조의 코어타임 회의 시간 동안 발언된 내용을 요약하여 기술합니다.

# 목차

## 들어가며

* [Home](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki) - 현재 페이지
* [malloclab_과제설명](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/malloclab_%EA%B3%BC%EC%A0%9C%EC%84%A4%EB%AA%85)

## 구현 관련 자료

* [동적 할당기 구현시 고려할 점(데이터 탐색 속도 증대, 메모리 최대 활용)](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/%EB%8F%99%EC%A0%81-%ED%95%A0%EB%8B%B9%EA%B8%B0-%EA%B5%AC%ED%98%84%EC%8B%9C-%EA%B3%A0%EB%A0%A4%ED%95%A0-%EC%A0%90(%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%83%90%EC%83%89-%EC%86%8D%EB%8F%84-%EC%A6%9D%EB%8C%80,-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EC%B5%9C%EB%8C%80-%ED%99%9C%EC%9A%A9))
* [성능 분석 방법](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/%EC%84%B1%EB%8A%A5-%EB%B6%84%EC%84%9D-%EB%B0%A9%EB%B2%95)
* [Explicit & Segregated Free List 방식 이해하기](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/Explicit-&-Segregated-free-list-%EB%B0%A9%EB%B2%95%EB%A1%A0-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)

## 공부 키워드

### 주차별 키워드

* 시스템 콜
* 데이터 세그먼트
* [메모리 단편화](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/%EB%A9%94%EB%AA%A8%EB%A6%AC-%EB%8B%A8%ED%8E%B8%ED%99%94)
* [sbrk/mmap](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/%EB%8F%99%EC%A0%81-%EB%A9%94%EB%AA%A8%EB%A6%AC-%ED%95%A0%EB%8B%B9-(%ED%9E%99,-sbrk-mmap,-malloc,-free))

### 동료 학습

* [가상 메모리, 페이징](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/%EA%B0%80%EC%83%81-%EB%A9%94%EB%AA%A8%EB%A6%AC,-%ED%8E%98%EC%9D%B4%EC%A7%95)
* [동적 메모리 할당 (힙, sbrk/mmap, malloc, free)](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/%EB%8F%99%EC%A0%81-%EB%A9%94%EB%AA%A8%EB%A6%AC-%ED%95%A0%EB%8B%B9-(%ED%9E%99,-sbrk-mmap,-malloc,-free))
* [메모리 단편화](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/%EB%A9%94%EB%AA%A8%EB%A6%AC-%EB%8B%A8%ED%8E%B8%ED%99%94)
* [메모리 할당 정책 (first fit, next fit, best fit)](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/%EB%A9%94%EB%AA%A8%EB%A6%AC-%ED%95%A0%EB%8B%B9-%EC%A0%95%EC%B1%85-(first-fit,-next-fit,-best-fit))
* [implicit free list, explicit free list](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/implicit-free-list,-explicit-free-list)
* demand-zero memory
* 시스템 콜
* DMA
* 이더넷

## 책 읽기

### [6장: 메모리 계층구조](https://jungle-compass.krafton.com/mod/page/view.php?id=1852)

### [8장: 예외적인 제어흐름](https://jungle-compass.krafton.com/mod/page/view.php?id=1853)

### [9장: 가상 메모리](https://jungle-compass.krafton.com/mod/page/view.php?id=1854)

- [9.1 물리 및 가상 주소 방식](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/9.1-%EA%B0%80%EC%83%81%EC%A3%BC%EC%86%8C-%EB%AC%BC%EB%A6%AC%EC%A3%BC%EC%86%8C)
- 9.2 주소 공간
- [9.3 캐싱 도구로서의 VM](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/9.3-%EC%BA%90%EC%8B%B1-%EB%8F%84%EA%B5%AC%EB%A1%9C%EC%84%9C%EC%9D%98-VM)
- 9.4 메모리 관리를 위한 도구로서의 VM
- [9.5 메모리 보호를 위한 도구로서의 VM](https://github.com/KraftonJungle4th/Classroom4_Week05_Team2_malloc-lab/wiki/9.5-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EB%B3%B4%ED%98%B8%EB%A5%BC-%EC%9C%84%ED%95%9C-%EB%8F%84%EA%B5%AC%EB%A1%9C%EC%84%9C%EC%9D%98-VM)
- 9.6 주소의 번역
- 9.7 사례 연구: 인텔 코어 i7/리눅스 메모리 시스템
- 9.8 메모리 매핑
- 9.9 동적 메모리 할당
- 9.10 가비지 컬렉션
- 9.11 C 프로그램에서의 공통된 메모리 관련 버그
- 9.12 요약

# 참고 자료

- [2015 Fall: 15-213 Introduction to Computer Systems (Carnegie Mellon University)](https://scs.hosted.panopto.com/Panopto/Pages/Sessions/List.aspx#folderID=%22b96d90ae-9871-4fae-91e2-b1627b43e25e%22&view=2&sortColumn=10&sortAscending=true&page=0&maxResults=50)
- Computer_Systems_A_Programmers_Perspective_3rd
- [백강민의 CS:APP 9장](https://erin-loft.tistory.com/148)