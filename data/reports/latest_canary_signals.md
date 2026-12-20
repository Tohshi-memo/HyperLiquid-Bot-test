# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T17:52:28.583290+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2165` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `0.0413` n `240`; crypto_major avg `0.0833` n `8`; equity avg `0.0222` n `170`; fx avg `-0.0013` n `6`; index avg `0.0001` n `27`; metal avg `0.006` n `21`; unknown avg `0.2307` n `1289`
- 1h: commodity avg `0.0151` n `13`; crypto_alt avg `0.1471` n `240`; crypto_major avg `0.2734` n `8`; equity avg `0.0484` n `170`; fx avg `0.0008` n `6`; index avg `0.0095` n `27`; metal avg `0.0036` n `21`; unknown avg `0.4988` n `1247`
- 4h: commodity avg `0.0008` n `13`; crypto_alt avg `-1.3413` n `240`; crypto_major avg `-1.2221` n `8`; equity avg `-0.204` n `170`; fx avg `0.0112` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0228` n `21`; unknown avg `0.3775` n `1233`
- 24h: commodity avg `0.0644` n `13`; crypto_alt avg `-0.5533` n `240`; crypto_major avg `0.473` n `8`; equity avg `-0.3143` n `170`; fx avg `0.0003` n `6`; index avg `-0.0096` n `27`; metal avg `0.0042` n `21`; unknown avg `-0.1677` n `982`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0532`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.05`, n `668`, weak_sample_signal
