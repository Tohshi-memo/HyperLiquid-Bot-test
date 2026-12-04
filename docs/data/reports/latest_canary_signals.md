# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T07:22:32.827624+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.319` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0711` n `13`; crypto_alt avg `-0.2938` n `240`; crypto_major avg `-0.2908` n `8`; equity avg `-0.3833` n `169`; fx avg `-0.0066` n `6`; index avg `-0.0334` n `27`; metal avg `-0.0229` n `21`; unknown avg `0.1109` n `1265`
- 1h: commodity avg `-0.0543` n `13`; crypto_alt avg `-0.2677` n `240`; crypto_major avg `-0.4277` n `8`; equity avg `-0.2112` n `169`; fx avg `0.0422` n `6`; index avg `-0.0103` n `27`; metal avg `-0.1025` n `21`; unknown avg `163.2984` n `1251`
- 4h: commodity avg `-0.1046` n `13`; crypto_alt avg `-0.7818` n `240`; crypto_major avg `-1.509` n `8`; equity avg `-1.3788` n `169`; fx avg `0.0425` n `6`; index avg `-0.19` n `27`; metal avg `-0.467` n `21`; unknown avg `168.5447` n `1217`
- 24h: commodity avg `-0.4801` n `13`; crypto_alt avg `-1.2521` n `240`; crypto_major avg `-2.2615` n `8`; equity avg `-2.2326` n `169`; fx avg `-0.0542` n `6`; index avg `-0.3217` n `27`; metal avg `-0.8781` n `21`; unknown avg `420.1353` n `1008`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
