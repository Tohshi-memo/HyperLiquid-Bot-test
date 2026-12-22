# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T09:07:57.828809+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.019` n `13`; crypto_alt avg `0.0839` n `240`; crypto_major avg `0.127` n `8`; equity avg `0.1269` n `188`; fx avg `-0.0011` n `6`; index avg `-0.0076` n `27`; metal avg `0.0593` n `21`; unknown avg `0.2074` n `1272`
- 1h: commodity avg `0.1932` n `13`; crypto_alt avg `0.9341` n `240`; crypto_major avg `1.2111` n `8`; equity avg `0.1978` n `188`; fx avg `0.0311` n `6`; index avg `-0.0131` n `27`; metal avg `0.1254` n `21`; unknown avg `1.0297` n `1262`
- 4h: commodity avg `0.4368` n `13`; crypto_alt avg `-0.0185` n `240`; crypto_major avg `-0.4668` n `8`; equity avg `-1.0182` n `188`; fx avg `0.0514` n `6`; index avg `-0.1012` n `27`; metal avg `0.004` n `21`; unknown avg `0.2796` n `1206`
- 24h: commodity avg `0.9184` n `13`; crypto_alt avg `-1.3918` n `240`; crypto_major avg `-0.7348` n `8`; equity avg `-2.9891` n `187`; fx avg `0.1134` n `6`; index avg `-0.2765` n `27`; metal avg `-0.3487` n `21`; unknown avg `0.948` n `976`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1236`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
