# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T09:52:32.227886+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5487` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0124` n `13`; crypto_alt avg `-0.1422` n `239`; crypto_major avg `-0.0586` n `8`; equity avg `-0.1307` n `168`; fx avg `0.0051` n `6`; index avg `-0.0111` n `27`; metal avg `-0.0089` n `20`; unknown avg `8.6712` n `1240`
- 1h: commodity avg `-0.0038` n `13`; crypto_alt avg `-0.4472` n `239`; crypto_major avg `-0.4997` n `8`; equity avg `-0.1997` n `168`; fx avg `0.0066` n `6`; index avg `-0.0258` n `27`; metal avg `-0.0237` n `20`; unknown avg `8.3968` n `1232`
- 4h: commodity avg `-0.0818` n `13`; crypto_alt avg `-1.2822` n `239`; crypto_major avg `-1.5971` n `8`; equity avg `-0.548` n `168`; fx avg `0.0107` n `6`; index avg `-0.0484` n `27`; metal avg `-0.1076` n `20`; unknown avg `9.724` n `1194`
- 24h: commodity avg `0.0629` n `13`; crypto_alt avg `-2.8939` n `239`; crypto_major avg `-1.7086` n `8`; equity avg `-0.0336` n `168`; fx avg `0.0167` n `6`; index avg `0.0217` n `27`; metal avg `-0.07` n `20`; unknown avg `336.0518` n `1077`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1484`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.056`, n `668`, weak_sample_signal
