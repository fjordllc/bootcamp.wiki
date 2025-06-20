`newspaper`でやっていることはgemを使わなくても`ActiveSupport::Notifications`で同じことができるので、徐々に置き換えていきます。

実際の作業はこんな感じです。

[AnswererWatcherをnewspaperからActiveSupport::Notificationsに移行 by komagata · Pull Request \#8835 · fjordllc/bootcamp](https://github.com/fjordllc/bootcamp/pull/8835)

このPRを参考にしてやってみてください。

## 参考

- [ActiveSupport::Notifications](https://api.rubyonrails.org/classes/ActiveSupport/Notifications.html)
- [Active Support の Instrumentation 機能 \- Railsガイド](https://railsguides.jp/v6.1/active_support_instrumentation.html)