# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T21:22:29.367307+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0253` n `13`; crypto_alt avg `0.0028` n `240`; crypto_major avg `0.013` n `8`; equity avg `-0.0992` n `168`; fx avg `0.0012` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0196` n `21`; unknown avg `0.0257` n `1251`
- 1h: commodity avg `0.0528` n `13`; crypto_alt avg `-0.3035` n `240`; crypto_major avg `-0.5238` n `8`; equity avg `-0.7848` n `168`; fx avg `-0.0022` n `6`; index avg `-0.0735` n `27`; metal avg `-0.0668` n `21`; unknown avg `5.9611` n `1193`
- 4h: commodity avg `0.1527` n `13`; crypto_alt avg `-0.2585` n `240`; crypto_major avg `0.1709` n `8`; equity avg `-0.02` n `168`; fx avg `-0.0016` n `6`; index avg `-0.01` n `27`; metal avg `0.1147` n `21`; unknown avg `403.4256` n `1169`
- 24h: commodity avg `0.1858` n `13`; crypto_alt avg `-0.9009` n `240`; crypto_major avg `-1.1874` n `8`; equity avg `-0.2964` n `168`; fx avg `-0.0563` n `6`; index avg `-0.062` n `27`; metal avg `0.7753` n `21`; unknown avg `160.2109` n `1064`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0578`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0543`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0528`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0505`, n `668`, weak_sample_signal
