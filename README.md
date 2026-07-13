# Bin Figure Lab

정적 1페이지 포트폴리오 사이트입니다. 별도 빌드 과정 없이 파일만 올리면 바로 동작합니다.

## 폴더 구성
```
index.html         메인 페이지 (이 파일 이름이 꼭 index.html이어야 루트 주소에서 열립니다)
vr-lab-demo.mp4     가상 피규어 전시관 섹션에서 재생되는 영상 (index.html과 반드시 같은 폴더에 있어야 합니다)
```

## GitHub에 올리기
1. GitHub에서 새 저장소(repository)를 만듭니다. (Public/Private 상관없음)
2. 저장소 페이지에서 **Add file → Upload files** 클릭
3. 이 폴더 안의 `index.html`과 `vr-lab-demo.mp4`를 **같이** 드래그해서 올립니다. (하위 폴더에 넣지 말고 저장소 루트에 바로 올려주세요)
4. Commit changes

## Vercel로 배포하기
1. https://vercel.com 에서 방금 만든 GitHub 저장소를 Import
2. Framework Preset은 **Other**로 두고 그대로 Deploy
3. 배포가 끝나면 `https://프로젝트이름.vercel.app` 주소로 접속해서 확인

## 확인 체크리스트
- 루트 주소로 들어갔을 때 사이트가 바로 뜨는지 (index.html이라 정상 작동해야 합니다)
- "가상 피규어 전시관" 섹션에서 영상이 재생되는지 (vr-lab-demo.mp4가 같은 위치에 있어야 함)
- 브라우저 콘솔(F12)에 404 에러가 없는지
