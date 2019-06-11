* communicate:
    - issues: 수시로 궁금하고 문제 해결이 필요한 부분을 issue로 올림, 총 11개가 만들어졌고, 8개를 끝마치고, 3개 해결 중.. <br>
      <img src="https://github.com/19-1-skku-oss/2019-1-OSS-L1/blob/martina/testing_martina/issue.jpg" width="400" height="300" style="margin-left:auto;margin-right:auto;display:block" />
    <br>

    - Projects: 8개의 project 실시, 3개 마치고, 5개 진행 중.. <br>
      <img src="https://github.com/19-1-skku-oss/2019-1-OSS-L1/blob/martina/testing_martina/project.png" width="400" height="300" style="margin-left:auto;margin-right:auto;display:block"/></div>
    <br>

    - wiki: 팀 Wiki에 우리가 이번 실습에서 프로젝트를 진행하면서 다같이 작업한 흔적들이 최대한 임팩트 있게 남을 수 있도록 노력했다. 소주제별로 페이지를 생성하여 wiki페이지를 통해 우리팀에 대한 정보를 파악할 수 있게 만들었다. <br>
      <img src="https://github.com/19-1-skku-oss/2019-1-OSS-L1/blob/martina/testing_martina/wiki.png" width="400" height="300" style="display:block;margin: 0 auto"/>
    <br>    

   - fork & pull request: 한국어를 위한 정적페이지를 따로 관리하기로 했을때, 기존 것을 fork 한 후 두번째 repository에서 호스팅.

   - Pytest issues : Pytest 본 프로젝트에 우리가 pytest를 공부하면서 느꼈던 어려운 점들을 질문하고 피드백 받음으로써 깃허브의 유용성을 느낄 수 있었음. <br>
     <img src="https://github.com/19-1-skku-oss/2019-1-OSS-L1/blob/master/docs/assets/img/posts/pytest_issues.png" width="500" height="600" style="display:block;margin: 0 auto"/>
  
<br>
<br>

* manage: 수많은 파일과 폴더를 Github를 통해 많은 사람들과 보다 효율적으로 관리하는 법을 익힘. 
  
<br>
<br>

* static page with Jekyllthemes: <br>
    민종(한글 페이지 담당) : 번역한 document를 static page로 보여주는 것이 제일 접근하기 좋고 보기 편하다는 생각에 static page에도 큰 관심을 쏟았습니다.
    기본적으로 jekyll 테마를 적용 시킨 후에 처음엔 다른 open source project에 있는 document들 처럼 만드는 것을 목표로 했습니다. 기본적인 기능은 테마 자체에서 쉽게 사용할 수 있도록 구현되어 있어서 크게 어려움을 겪진 않았습니다. <br>
    우리가 만든 두개의 static page를 모두 보여주기 위해 기존에 적용되어 있던 static page는 fork 하여 다른 repo로 옮겼고, 기존에 잇는 repo에서 작업을 하고 난 후에 옮긴 repo에 pull request하는 방식으로 운용하였습니다.<br>
    
    영숙(영문 페이지 담당) : 기존에 한국어 깃헙 페이지가 적용 되어 있는 상황에서 새로운 테마를 바로 끌고 와 적용 시키는 데에 대한 두려움(?)이 있었기 때문에 일단 ruby를 활용하여 Jekyll 테마를 로컬에서 적용 시켜 볼 수 있는 기능을 사용했다. <br>
    이 때 상단 로고 및 메인 화면 배경사진 등 대략적인 페이지 레이아웃에 변화를 준 후 변경된 테마를 themes 브랜치를 생성하여 로컬에서 원격 저장소로 push하였다. 내 컴퓨터 프로그램 상에서 테마 코드에 변화를 주면 아래 보이는 스크린샷처럼 'local:...'의 주소로 웹페이지 생성이 되면서 그때 그때 페이지가 변화 되는 모습을 볼 수 있다.<br>
    <img src="https://github.com/19-1-skku-oss/2019-1-OSS-L1/blob/martina/testing_martina/theme_ruby.png" width="400" height="600" style="display:block;margin: 0 auto"/>