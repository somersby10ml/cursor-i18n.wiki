```
Q: 패치 후에도 Cursor가 한국어로 표시되지 않습니다

Cursor를 완전히 재시작했는지 확인
패치가 성공적으로 적용되었는지 확인 (성공 메시지 확인)
```

```
Q: 패치 후 Cursor가 시작되지 않습니다

"bun run restore" 또는 `bunx github:somersby10ml/cursor-language-patch --restore` 실행
여전히 문제가 있다면 백업 파일에서 수동 복원
```

```
Q: 번역 파일을 찾을 수 없습니다

lang/ko.ts 파일이 있는지 확인
실행 중 오류 메시지를 확인
```

기타 문제가 발생하면
- 먼저 복원 옵션을 시도
- 콘솔 출력에서 오류 메시지 확인
- 상세한 정보와 함께 GitHub 이슈 등록