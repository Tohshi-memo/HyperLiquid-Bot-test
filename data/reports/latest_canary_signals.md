# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T20:52:32.409540+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.43` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0041` n `13`; crypto_alt avg `0.0229` n `240`; crypto_major avg `0.0111` n `8`; equity avg `-0.1244` n `188`; fx avg `-0.0029` n `6`; index avg `-0.0039` n `27`; metal avg `0.001` n `21`; unknown avg `164.6294` n `1294`
- 1h: commodity avg `0.123` n `13`; crypto_alt avg `-0.104` n `240`; crypto_major avg `-0.5832` n `8`; equity avg `-0.1096` n `188`; fx avg `-0.009` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0312` n `21`; unknown avg `11.2368` n `1264`
- 4h: commodity avg `0.0804` n `13`; crypto_alt avg `-0.5694` n `240`; crypto_major avg `-1.3846` n `8`; equity avg `0.0257` n `188`; fx avg `-0.0183` n `6`; index avg `0.0454` n `27`; metal avg `-0.0504` n `21`; unknown avg `12.4737` n `1258`
- 24h: commodity avg `0.3105` n `13`; crypto_alt avg `-3.8224` n `240`; crypto_major avg `-4.0236` n `8`; equity avg `-0.2545` n `187`; fx avg `-0.1291` n `6`; index avg `-0.009` n `27`; metal avg `-0.253` n `21`; unknown avg `5.7083` n `862`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
