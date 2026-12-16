# 聰明錢追蹤 Smart Money Tracker

比特幣專屬追蹤 App（Capacitor 打包 Android）。

- 聰明錢：掃描最新區塊大額 BTC 交易、即時監聽未確認大額交易、點交易看移轉路徑、貼地址/txid 追下一跳
- 情緒：恐懼貪婪指標儀表板（alternative.me）+ 30 天走勢
- 減半：即時倒數、歷年減半時間與區塊獎勵

App icon：愛因斯坦騎鯨魚（assets/icon.png）。

## Mac 編譯
```bash
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync
npx cap open android
```
