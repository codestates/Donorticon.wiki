## 🧑🏻‍💻 팀장: 김수영
* Role: Team Leader
* Position: Full-Stack
* Stack: React, Redux-Toolkit, Styled-ComponentsNode.js, Nodemailer, Express, Sequelize, MySql, Socket.io, AWS
* [Github](https://github.com/seanswim)

<details>
  <summary>⭐️ Contribution</summary>
  <div markdown="1">
    <h3>Common</h3>
    <ul>
      <li>Client FlowChart 작성</li>
      <li>WireFrame 작성</li>
    </ul>
    <h3>Front</h3>
    <details>
      <summary>Landing Page</summary>
      <ul>
        <li>랜딩 페이지 컴포넌트 제작</li>
        <li>랜딩 페이지 CSS</li>
        <li>scroll 위치에 따라 기프티콘 수 0부터 전체수가 보이도록 인터렉션 적용</li>
        <li>기부 버튼을 랜딩 페이지에 고정</li>
      </ul>
    </details>
    <details>
      <summary>Modal</summary>
      <ul>
        <li>이미지 업로드 모달 컴포넌트 제작</li>
        <li>Drag & Drop 기능</li>
        <li>이미지와 함께 메세지 전송 가능</li>
        <li>이미지가 없는 경우, 기부 버튼 비활성화</li>
      </ul>
    </details>
    <details>
      <summary>Helper Detail Page</summary>
      <ul>
        <li>이미지 슬라이드 컴포넌트 제작</li>
        <li>기부하기 버튼을 클릭하면, 이미지 업로드 모달창을 이용해 Gifticon 기부 가능</li>
      </ul>
    </details>
    <details>
      <summary>DM Page</summary>
      <ul>
        <li>Gifticon 기부시 DM Room 생성</li>
        <li>DM 페이지를 통해 채팅 가능</li>
        <li>DM 페이지를 통해 이미지 공유 가능</li>
        <li>DM 페이지 컴포넌트 제작</li>
        <li>DM 페이지 CSS</li>
      </ul>
    </details>
    <details>
      <summary>Gifticon Detail Page</summary>
      <ul>
        <li>Helper</li>
        <ul>
          <li>Gifticon 상태를 사용함으로 변경시,</li>
          <ul>
            <li>인증 사진 업로드</li>
            <li>감사 메세지 전송</li>
          </ul>
          <li>감사 메세지 전송시, DM 페이지에서 확인 가능</li>
        </ul>
      </ul>
    </details>
  <h3>Server</h3>
  <ul>
    <li>Nodemailer를 이용한 이메일 인증</li>
    <li>S3 이미지 업로드 </li>
    <li>Socket.io를 이용한 채팅기능 구현</li>
  </ul>
  <h3>Deploy</h3>
    <details>
      <summary>AWS 배포</summary>
      <ul>
        <li>EC2 / S3 / RDS 설정</li>
        <li>Cloudfront 세팅 </li>
        <li>도메인 구매 및 인증서 발급</li>
        <li>클라이언트 및 서버 HTTPS 배포</li>
      </ul>
    </details>
  </div>
</details>

## 👩🏻‍💻 Tia Hwang
* Role: Team Member
* Position: Full-Stack
* Stack: React, Redux-toolkit, Styled-components, Nodejs, Sequelize, MySql 
* [Github](https://github.com/tiatiahwang)

<details>
  <summary>⭐️ Contribution</summary>
  <div markdown="1">
모든 페이지 반응형 구현
  <h3>Common</h3>
  <ul>
    <li>GitHub README.MD 작성</li>
    <li>GitHub wiki 정리</li>
    <li>WireFrame 최종 수정</li>
  </ul>
  <h3>Front</h3>
  <details>
    <summary>Landing Page</summary>
    <ul>
      <li>랜딩 페이지 디자인 및 애니메이션 최종 수정</li>
    </ul>
  </details>
  <details>
    <summary>Header/Footer</summary>
    <ul>
      <li>매 페이지마다 상단과 하단에 고정 위치</li>
      <li>state를 이용해서 로그인/로그아웃시 Header 문구 변경</li>
      <li>팀 GitHub 과 Notion 링크, 개인 GitHub 링크 Footer에 추가</li>
    </ul>
  </details>
  <details>
    <summary>Loader</summary>
    <ul>
      <li>아래의 경우에 Loader 컴포넌트가 몇 초간 뜨도록 설정</li>
      <ul>
        <li>회원가입 후 이메일 인증시</li>
        <li>이메일 인증을 하지 않고 로그인 시도할 때</li>
        <li>Helper List 페이지 접속시</li>
        <li>Helper Detail 페이지 접속시</li>
        <li>Mypage 페이지 접속시</li>
        <li>Gifticon List 페이지 접속시</li>  
      </ul>
    </ul>
  </details>
  <details>
    <summary>SignIn page</summary>
    <ul>
      <li>Giver</li>
      <ul>
        <li>구글 로그인</li>
        <li>카카오 로그인</li>
      </ul>
    </ul>
  </details>
  <details>
    <summary>Helper List Page</summary>
    <ul>
      <li>Helper 카테고리 필터링 기능</li>
      <li>Gifticon 카테고리 필터링 기능</li>
      <li>선택한 카테고리에 해당되는 Helper가 없을 경우, 안내 문구 출력</li>
      <li>Pagination 기능</li>
    </ul>
  </details>
  <details>
    <summary>Gifticon List Page</summary>
    <ul>
      <li>Gifticon 상태 필터링 기능 </li>
      <li>선택한 Gifticon 상태에 해당되는 Gifticon이 없을 경우, 안내 문구 출력</li>
      <li>Pagination 기능</li>
      <li>Giver</li>
      <ul>
        <li>연탄 포인트에 따른, 연탄 사진과 점수 출력</li>
        <li>연탄 포인트 문구 옆의 물음표 아이콘에 마우스를 가져가거나 클릭시, 연탄 포인트에 대한 설명 문구 뜨도록 설정</li>
        <li>기부한 Gifticon이 없을 경우, Helper List 페이지로 이동하는 기부 버튼 출력</li>
      </ul>
      <li>Helper</li>
        <ul>
          <li>기부 받은 Gifticon이 없을 경우, 안내 문구 출력</li>
          <li>기부 받은 Gifticon이 있을 경우, 기부 받은 Gifticon 총 갯수에 대해 문구 출력</li>
        </ul>
      </ul>
    </details>
    <details>
      <summary>Gifticon Detail Page</summary>
      <ul>
        <li>Giver</li>
        <ul>
          <li>기부한 Gifticon의 상태(사용함/수락함/확인중/거절됨/만료됨) 확인 가능</li>
          <li>기부한 Gifticon의 상태가 사용함인 경우,</li>
          <ul>
            <li>Helper가 보낸 인증 사진이 있는 경우, 인증 사진 출력</li>
            <li>Helper가 보낸 인증 사진이 없는 경우, noimage 이미지 출력</li>
          </ul>
        </ul>
        <li>Helper</li>
          <ul>
            <li>Gifticon 상태를 사용함/수락함/거절됨/만료됨으로 변경 가능</li>
            <li>Gifticon 신고시,</li>
            <ul>
              <li>모달창으로 상태 변경 불가에 대한 안내</li>
              <li>해당 Giver의 연탄 포인트 -1점 벌점 부여</li>
            </ul>
            <li>Gifticon 상태를 신고됨/거절됨/만료됨으로 변경시, Gifticon 이미지가 noaccess 이미지로 변경됨</li>
            <li>Gifticon 상태를 거절됨으로 변경시,</li>
            <ul>
              <li>모달창으로 상태 변경 불가에 대한 안내</li>
              <li>거절 메세지 전송 기능</li>
            </ul>
            <li>Gifticon 상태를 사용함으로 변경시, 최대 5개(5점)까지 해당 Giver에게 연탄 포인트 부여</li>
          </ul>
      </ul>
    </details>
    <h3>Server</h3>
    <details>
      <summary>Nodemailer</summary>
      <ul>
        <li>HTML을 이용해 인증 이메일 템플릿 설정</li>
      </ul>
    </details>
    <details>
      <summary>SignIn</summary>
      <ul>
        <li>구글 로그인</li>
        <li>카카오 로그인</li>
      </ul>
    </details>
    <details>
      <summary>Helper List</summary>
      <ul>
        <li>Helper 목록</li>
        <li>기프티콘 필터링</li>
        <li>Pagination</li>
      </ul>
    </details>
    <details>
      <summary>Gifticon List</summary>
      <ul>
        <li>기프티콘 정보 불러오기</li>
        <li>기프티콘 필터링</li>
        <li>Pagination</li>
      </ul>
    </details>
    <details>
      <summary>Gifticon Detail</summary>
      <ul>
        <li>기프티콘 상태 변경</li>
        <li>기프티콘 신고</li>
        <li>연탄 포인트 저장</li>
      </ul>
    </details>
  </div>
</details>

## 🧑🏻‍💻 Jinhyeok Heo
* Role: Team Member
* Position: Full-Stack
* Stack:React, Redux-Toolkit, Styled-Components, Node.js, JWT, Sequelize, Mysql
* [Github](https://github.com/Jin-hyeok2)

<details>
  <summary>⭐️ Contribution</summary>
  <div markdown="1">
    <h3>Common</h3>
    <ul>
      <li>WireFrame 작성</li>
    </ul>
    <h3>Front</h3>
    <details>
      <summary>Modal</summary>
      <ul>
        <li>재사용이 가능한 Modal 컴포넌트 제작</li>
      </ul>
    </details>
    <details>
      <summary>Router</summary>
      <ul>
        <li>로그인 상태에 따라 유저가 로그인이 필요한 페이지로 직접 접근 시 랜딩페이지 이동</li>
      </ul>
    </details>
    <details>
      <summary>SignIn page</summary>
      <ul>
        <li>Giver</li>
        <ul>
          <li>일반 로그인</li>
          <li>게스트 로그인</li>
        </ul>
        <li>Helper</li>
        <ul>
          <li>일반 로그인</li>
          <li>게스트 로그인</li>
        </ul>
      </ul>
    </details>
    <details>
      <summary>SignUp page</summary>
      <ul>
        <li>Giver</li>
        <ul>
          <li>유저 입력 정보 유효성 검사</li>
          <li>회원 정보 입력 후 유효성 검사 미통과 항목에 관하여 입력창 아래 경고 메세지 출력</li>
        </ul>
        <li>Helper</li>
        <ul>
          <li>유저 입력 정보 유효성 검사</li>
          <li>수집 정보에 따른 렌더링 화면 변경</li>
          <li>회원 정보 수집 단계에 따른 진행 현황 보기 기능</li>
          <li>우편 번호 및 주소 검색 기능</li>
          <li>회원 정보 입력 후 유효성 검사 미통과 항목에 관하여 입력창 아래 경고 메세지 출력</li>
        </ul>
      </ul>
    </details>
    <details>
      <summary>Mypage</summary>
      <ul>
        <li>Giver</li>
        <ul>
          <li>유저 정보 수정 기능 및 항목별 유효성 검사</li>
          <li>프로필 사진 수정 기능</li>
        </ul>
        <li>Helper</li>
        <ul>
          <li>유저 정보 수정 기능 및 항목별 유효성 검사</li>
          <li>갤러리 및 프로필 사진 수정 기능</li>
        </ul>
      </ul>
    </details>
    <details>
      <summary>Helper Detail Page</summary>
      <ul>
        <li>헬퍼 회원 정보 노출</li>
        <li>헬퍼 활동 지역에 따른 지도 및 마커 표시 기능</li>
      </ul>
    </details>
    <details>
      <summary>JWT</summary>
      <ul>
        <li>토큰 만료 시 자동 로그아웃</li>
      </ul>
    </details>
    <h3>Server</h3>
      <details>
        <summary>JWT</summary>
        <ul>
          <li>Access Token 유효성 검사</li>
          <li>Access Token 만료시</li>
          <ul>
            <li>Refresh Token이 유효할 시 Access Token을 재발급</li>
            <li>Refresh Token이 만료될 시 Access Token을 발급하지 않고 발급 되어있는 Refresh Token을 삭제</li>
          </ul>
        </ul>
    </details>
  </div>
</details>

## 🧑🏻‍💻 Homin Kim
* Role: Team Member
* Position: Back-End
* Stack: Node.js, Sequelize, JWT
* [Github](https://github.com/mubarmig)

<details>
  <summary>⭐️ Contribution</summary>
  <div markdown="1">
    <h3>Common</h3>
    <ul>
      <li>WireFrame 작성</li>
      <li>API 문서 작성</li>
    </ul>
    <h3>Server</h3>
    <details>
      <summary>SignIn</summary>
      <ul>
        <li>일반 로그인</li>
        <ul>
          <li>클라이언트에서 보내준 요청 본문과 데이터베이스 상에 있는 데이터와 일치할 시 로그인 승인</li>
        </ul>
        <li>게스트 로그인</li>
        <ul>
          <li>게스트 로그인 버튼 클릭시 데이터베이스에 게스트 고유 데이터를 즉시 생성</li>
          <li>로그아웃 시 데이터 삭제</li>
        </ul>
      </ul>
    </details>
    <details>
      <summary>SignUp</summary>
      <ul>
        <li>데이터베이스에서 이메일 중복검사를 실시하여 중복되지 않으면 새로운 회원정보를 생성</li>
      </ul>
    </details>
    <details>
      <summary>Mypage</summary>
      <ul>
        <li>Giver</li>
        <ul>
          <li>회원정보 조회</li>
          <ul>
            <li>토큰의 유효성 검사</li>
            <li>유효한 토큰이면 해당하는 회원 정보를 클라이언트에 응답으로 전달</li>
          </ul>
          <li>회원정보 수정</li>
          <ul>
            <li>토큰의 유효성 검사</li>
            <li>유효한 토큰이면 클라이언트 요청한 부분의 데이터를 수정</li>
          </ul>
        </ul>
        <li>Helper</li>
        <ul>
          <li>회원정보 조회</li>
          <ul>
            <li>토큰의 유효성 검사</li>
            <li>유효한 토큰이면 해당하는 회원 정보를 클라이언트에 응답으로 전달</li>
          </ul>
          <li>회원정보 수정</li>
          <ul>
            <li>토큰의 유효성 검사</li>
            <li>유효한 토큰이면 클라이언트 요청한 부분의 데이터를 수정</li>
          </ul>
          <li>회원 갤러리 사진 추가</li>
          <ul>
            <li>갤러리 사진을 url로 변환하여 저장</li>
            <li>클라이언트에 url 전달</li>
          </ul>
          <li>회원 갤러리 사진 삭제</li>
          <ul>
            <li>삭제를 원하는 갤러리 사진의 url을 전달받음</li>
            <li>해당 url을 조회한 다음 삭제</li>
          </ul>
        </ul>
      </ul>
    </details>
    <details>
      <summary>Helper Detail Page</summary>
      <ul>
        <li>Helper가 지원하는 취약 계층 조회</li>
        <li>Helper가 지원받고 싶은 키프티콘 카테고리 조회</li>
        <li>Helper가 마이페이지에 올린 갤러리 이미지 조회</li>
      </ul>
    </details>
    <details>
      <summary>Database</summary>
      <ul>
        <li>모델 생성</li>
        <li>로컬 환경에서 테스트할 더미 데이터 생성</li>
      </ul>
    </details>
  </div>
</details>