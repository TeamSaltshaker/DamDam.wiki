# Release Notes

프로젝트의 기술적 변경 사항에 대한 기록입니다.

---

### v1.0.1

2025-06-20

- Alamofire 패키지 제거, ReactorKit 패키지 추가
- ViewModel을 ReactorKit으로 마이그레이션
- Coordinator 구현
- URLMetadata, URLValidation 엔티티 통합
- URL 적합성 검사 및 메타데이터 추출 알고리즘 개선
- 클립의 썸네일 이미지로 스크린샷 사용(일부 URL 제외)
- URL 수정할 경우, 읽지 않은 상태로 변경
- 폴더 및 클립 수정 시, 변경 사항이 없더라도 저장 가능하도록 변경
- 폴더 및 클립이 없을 시, 화면 중앙에 '추가하기' 버튼 표시
- 폴더 제목 길이 제한을 10자에서 100자로 확장
- TextField 우측에 Clear 버튼 추가
- 폴더 및 클립 추가 시, TextField 자동 포커싱
- ShareExtension에서 앱이 보이지 않는 현상 수정
- FolderView의 TableView를 CollectionView로 마이그레이션
- FolderView의 Long Tap UI/UX 개선
- UI 간격 및 제약 수정

---

### v1.0.0

2025-06-13

- MVP 구현 완료
- App Store 배포