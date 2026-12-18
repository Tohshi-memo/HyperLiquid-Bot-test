# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T20:52:30.032268+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0088` n `13`; crypto_alt avg `-0.0311` n `240`; crypto_major avg `-0.1806` n `8`; equity avg `-0.0156` n `170`; fx avg `-0.0137` n `6`; index avg `-0.0165` n `27`; metal avg `-0.0172` n `21`; unknown avg `4.4308` n `1279`
- 1h: commodity avg `0.0319` n `13`; crypto_alt avg `-0.1251` n `240`; crypto_major avg `-0.1054` n `8`; equity avg `0.2214` n `170`; fx avg `-0.0252` n `6`; index avg `-0.0168` n `27`; metal avg `-0.0233` n `21`; unknown avg `32.0422` n `1249`
- 4h: commodity avg `0.0517` n `13`; crypto_alt avg `0.3112` n `240`; crypto_major avg `0.0282` n `8`; equity avg `0.3662` n `170`; fx avg `-0.0092` n `6`; index avg `-0.008` n `27`; metal avg `0.0293` n `21`; unknown avg `25.6573` n `1247`
- 24h: commodity avg `-0.0409` n `13`; crypto_alt avg `-0.064` n `240`; crypto_major avg `-0.5763` n `8`; equity avg `0.9814` n `170`; fx avg `-0.0651` n `6`; index avg `0.0646` n `27`; metal avg `-0.3059` n `21`; unknown avg `6.9973` n `1111`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1207`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1153`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0849`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0828`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0815`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `669`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0773`, n `669`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0741`, n `669`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0728`, n `669`, weak_sample_signal
