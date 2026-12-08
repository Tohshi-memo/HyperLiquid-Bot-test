# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T15:07:29.305897+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.446` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.0789` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0103` n `13`; crypto_alt avg `-0.113` n `240`; crypto_major avg `-0.1703` n `8`; equity avg `-0.5992` n `169`; fx avg `-0.0052` n `6`; index avg `-0.0602` n `27`; metal avg `-0.0286` n `21`; unknown avg `-0.0286` n `1252`
- 1h: commodity avg `-0.0248` n `13`; crypto_alt avg `-0.9147` n `240`; crypto_major avg `-1.0818` n `8`; equity avg `-0.5116` n `169`; fx avg `0.0078` n `6`; index avg `-0.0029` n `27`; metal avg `0.0734` n `21`; unknown avg `0.0228` n `1256`
- 4h: commodity avg `-0.104` n `13`; crypto_alt avg `-1.0562` n `240`; crypto_major avg `-1.4936` n `8`; equity avg `-1.1457` n `169`; fx avg `-0.0213` n `6`; index avg `-0.0476` n `27`; metal avg `-0.0533` n `21`; unknown avg `0.2069` n `1236`
- 24h: commodity avg `-0.2821` n `13`; crypto_alt avg `0.9473` n `240`; crypto_major avg `-1.458` n `8`; equity avg `3.3529` n `169`; fx avg `0.121` n `6`; index avg `0.0646` n `27`; metal avg `-0.1131` n `21`; unknown avg `10.02` n `1130`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
