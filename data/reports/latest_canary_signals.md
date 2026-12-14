# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T12:52:35.358065+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0926` n `13`; crypto_alt avg `0.1045` n `240`; crypto_major avg `0.2093` n `8`; equity avg `0.114` n `169`; fx avg `0.0082` n `6`; index avg `0.0185` n `27`; metal avg `0.0983` n `21`; unknown avg `0.7977` n `1275`
- 1h: commodity avg `-0.2` n `13`; crypto_alt avg `-0.0082` n `240`; crypto_major avg `0.1209` n `8`; equity avg `-0.1821` n `169`; fx avg `0.0018` n `6`; index avg `-0.019` n `27`; metal avg `0.2255` n `21`; unknown avg `0.3281` n `1249`
- 4h: commodity avg `-0.2104` n `13`; crypto_alt avg `-0.322` n `240`; crypto_major avg `-0.1401` n `8`; equity avg `-0.2937` n `169`; fx avg `0.0062` n `6`; index avg `-0.0369` n `27`; metal avg `0.264` n `21`; unknown avg `20.6023` n `1227`
- 24h: commodity avg `-0.0228` n `13`; crypto_alt avg `-0.4417` n `240`; crypto_major avg `-0.5104` n `8`; equity avg `-0.8328` n `169`; fx avg `-0.0356` n `6`; index avg `-0.0563` n `27`; metal avg `-0.3074` n `21`; unknown avg `0.0446` n `1013`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
