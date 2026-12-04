# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T10:22:32.411449+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0095` n `13`; crypto_alt avg `0.6312` n `240`; crypto_major avg `1.0235` n `8`; equity avg `0.4781` n `169`; fx avg `-0.0001` n `6`; index avg `0.0436` n `27`; metal avg `0.0588` n `21`; unknown avg `0.3999` n `1267`
- 1h: commodity avg `-0.0564` n `13`; crypto_alt avg `0.2125` n `240`; crypto_major avg `0.6201` n `8`; equity avg `0.649` n `169`; fx avg `-0.035` n `6`; index avg `0.0563` n `27`; metal avg `0.0085` n `21`; unknown avg `-0.0752` n `1253`
- 4h: commodity avg `-0.337` n `13`; crypto_alt avg `-0.2753` n `240`; crypto_major avg `-0.6895` n `8`; equity avg `0.6813` n `169`; fx avg `0.0183` n `6`; index avg `0.0593` n `27`; metal avg `0.0836` n `21`; unknown avg `3.842` n `1165`
- 24h: commodity avg `-0.6547` n `13`; crypto_alt avg `0.2575` n `240`; crypto_major avg `-0.6875` n `8`; equity avg `-0.8711` n `169`; fx avg `-0.0513` n `6`; index avg `-0.2215` n `27`; metal avg `-0.905` n `21`; unknown avg `345.3064` n `1084`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0595`, n `668`, weak_sample_signal
