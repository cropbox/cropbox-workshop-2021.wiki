* 제목: 작물모형 개발을 위한 Cropbox 프레임워크 실습
* 주최: 국립원예특작과학원 온난화대응농업연구소, 워싱턴대학교 (University of Washington)
* 일자: 2021년 11월 4일/18일, 12월 2일/16일 목요일 (2주 간격)
* 시간: 오전 9시 30분 ~ 12시 30분
* 장소: 온라인 (Zoom 화상회의 및 JupyterHub 실습)

* 목적

최근 작물모형(crop model)에 대한 관심이 농업과학 전반에서 대두되고 있지만 대개 기존의 모형을 가져와서 사용하는 것에 그치고 모형을 직접 개발하는 사례는 많지 않았습니다. 작물모형을 만들기 위해서는 여러 분야의 지식과 경험이 필요하고 그중에서 특히 실제 컴퓨터 코드를 작성하는 부분에서 기술적인 난관에 직면하는 경우가 많았기 때문입니다. 본 워크샵에서는 이러한 작물모형 개발의 전반적인 과정을 [Cropbox](https://github.com/cropbox/Cropbox.jl) 프레임워크를 통해 직접 경험해보는 것을 목표로 하고 있습니다. Cropbox는 작물모형의 설계부터 코드 구현, 실험 수행, 결과 해석 및 시각화까지의 전 과정을 지원하는 도메인 특화 언어(domain-specific language)이며 [Julia](https://julialang.org) 프로그래밍 언어 기반으로 구동합니다. 워크샵은 Cropbox 기반으로 개발된 마늘 모형의 사례를 중심으로 생물계절, 광합성 등 핵심 요소들이 어떻게 설계되고 구현되었는지 들여다보며 간단한 모형을 직접 만들어보는 실습을 위주로 진행할 예정입니다.

* 내용
  - 1회 (11월 4일): [Cropbox 프레임워크 소개](https://nbviewer.org/github/cropbox/cropbox-workshop-2021/blob/main/01-Introduction.ipynb)
  - 2회 (11월 18일): [Cropbox 응용 I: 광합성 모형](https://nbviewer.org/github/cropbox/cropbox-workshop-2021/blob/main/02-Photosynthesis.ipynb)
  - 3회 (12월 2일): [Cropbox 응용 II: 생물계절 모형](https://nbviewer.org/github/cropbox/cropbox-workshop-2021/blob/main/03-Phenology.ipynb)
  - 4회 (12월 16일): [Cropbox 응용 III: 모형 통합](https://nbviewer.org/github/cropbox/cropbox-workshop-2021/blob/main/04-Integration.ipynb)
  - 순차적으로 진행되므로 빠짐없이 수강하는 것을 권장

* 강사: 워싱턴대학교 박사후연구원 윤경담
* 도움
  - 워싱턴대학교 김수형 교수님
  - USDA-ARS 서범석 박사님
  - 온난화대응농업연구소 문경환 연구관님, 신민지 연구사님, 이성은 연구사님, 정선우 박사님, 김병혁 박사님

* 참고자료
  - [Cropbox 설치 가이드](https://raw.githubusercontent.com/wiki/cropbox/cropbox-workshop-2021/files/cropbox설치가이드.pptx) (서범석 박사님 제공)