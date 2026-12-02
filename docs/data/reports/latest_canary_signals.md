# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T02:52:39.253307+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0095` n `13`; crypto_alt avg `0.0037` n `240`; crypto_major avg `0.0382` n `8`; equity avg `-0.2985` n `168`; fx avg `-0.003` n `6`; index avg `-0.024` n `27`; metal avg `0.0779` n `21`; unknown avg `5.0553` n `1266`
- 1h: commodity avg `0.0266` n `13`; crypto_alt avg `0.1225` n `240`; crypto_major avg `0.1374` n `8`; equity avg `-1.0857` n `168`; fx avg `-0.0125` n `6`; index avg `-0.1057` n `27`; metal avg `0.0527` n `21`; unknown avg `1.3767` n `1260`
- 4h: commodity avg `0.0773` n `13`; crypto_alt avg `-0.1662` n `240`; crypto_major avg `0.1321` n `8`; equity avg `-0.4277` n `168`; fx avg `-0.0459` n `6`; index avg `0.0163` n `27`; metal avg `-0.2152` n `21`; unknown avg `260.0357` n `1242`
- 24h: commodity avg `1.2135` n `13`; crypto_alt avg `-1.6551` n `240`; crypto_major avg `-1.4049` n `8`; equity avg `-0.323` n `168`; fx avg `0.0279` n `6`; index avg `0.0213` n `27`; metal avg `-0.2069` n `21`; unknown avg `1.6659` n `1104`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0469`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0457`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0444`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0441`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0441`, n `668`, weak_sample_signal
