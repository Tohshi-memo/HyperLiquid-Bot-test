# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T20:37:29.244145+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0634` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0573` n `13`; crypto_alt avg `-0.2329` n `240`; crypto_major avg `-0.421` n `8`; equity avg `-0.1356` n `188`; fx avg `-0.0058` n `6`; index avg `-0.0103` n `27`; metal avg `0.0198` n `21`; unknown avg `10.594` n `1292`
- 1h: commodity avg `0.1213` n `13`; crypto_alt avg `-0.1037` n `240`; crypto_major avg `-0.4446` n `8`; equity avg `0.0625` n `188`; fx avg `-0.0027` n `6`; index avg `0.0057` n `27`; metal avg `-0.0342` n `21`; unknown avg `11.1774` n `1266`
- 4h: commodity avg `0.1991` n `13`; crypto_alt avg `-0.1722` n `240`; crypto_major avg `-1.0118` n `8`; equity avg `0.3246` n `188`; fx avg `-0.0168` n `6`; index avg `0.0516` n `27`; metal avg `-0.0436` n `21`; unknown avg `11.4473` n `1256`
- 24h: commodity avg `0.3113` n `13`; crypto_alt avg `-4.1903` n `240`; crypto_major avg `-4.3801` n `8`; equity avg `-0.1849` n `187`; fx avg `-0.1319` n `6`; index avg `-0.0103` n `27`; metal avg `-0.2553` n `21`; unknown avg `5.7818` n `862`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1293`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
