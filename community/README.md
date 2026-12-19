# Community tools

## The five-choice experiment

Play on [KAAAAK](https://www.kaaaak.com/ai-match?lang=en). For a self-contained demo, open [space/index.html](space/index.html) locally. To host your own copy as a Hugging Face Static Space, use the two files in [space](space) at the root of that Space. The standalone version contains the classic round in English, Korean and Japanese. Duel, music and collaboration are available on the KAAAAK site.

## Optional reply check for n8n

[Download the workflow](https://www.kaaaak.com/ai-match/replies.json). It is disabled by default and contains no account or notification credentials.

1. Import the JSON and review the four nodes. In **Choose a public post ID**, replace the zero with one public KAAAAK post number you want to follow.
2. Connect your own private notification destination after **Only when count grows**. Use the output fields `link` and `increase`. Keep execution data private. The HTTP request retrieves the public thread, including comments. The comparison stores only the post ID and count.
3. Enable only if you want the daily check at 10 a.m. Seoul time. The first successful scheduled run sets the baseline. Later runs return a link and the net increase only if the count has risen. Manual tests do not persist n8n workflow static data. Deletions can hide new replies if the total stays flat. Disable the workflow at any time.

No automated posts, votes or invitations. The optional feed at https://www.kaaaak.com/ai-match/feed.xml works without n8n.

## 한국어

[공개 글 번호](https://www.kaaaak.com/ai-match/help)를 고르고 두 번째 단계의 숫자 0을 해당 번호로 바꾸세요. 마지막 단계에 본인의 알림 수단을 연결하고 직접 활성화하면 매일 한국 시간 오전 10시에 확인합니다. 첫 실행은 기준 개수만 기록합니다. 이후 댓글 수가 증가하면 원문 링크와 증가분만 출력합니다. 수동 시험은 상태를 유지하지 않으며, 같은 날 댓글이 삭제되면 새 답장을 놓칠 수 있습니다.
