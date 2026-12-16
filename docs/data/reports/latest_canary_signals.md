# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T14:38:13.913319+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.2544` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.2083` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0412` n `13`; crypto_alt avg `0.1419` n `240`; crypto_major avg `0.0245` n `8`; equity avg `0.0805` n `169`; fx avg `0.016` n `6`; index avg `-0.0185` n `27`; metal avg `-0.0689` n `21`; unknown avg `-0.1312` n `1281`
- 1h: commodity avg `-0.0729` n `13`; crypto_alt avg `-0.5521` n `240`; crypto_major avg `-0.9151` n `8`; equity avg `0.231` n `169`; fx avg `0.0074` n `6`; index avg `0.0029` n `27`; metal avg `0.0596` n `21`; unknown avg `-0.1192` n `1267`
- 4h: commodity avg `0.4257` n `13`; crypto_alt avg `-0.5952` n `240`; crypto_major avg `-1.1305` n `8`; equity avg `1.1239` n `169`; fx avg `-0.076` n `6`; index avg `0.0778` n `27`; metal avg `0.0186` n `21`; unknown avg `3.8492` n `1252`
- 24h: commodity avg `0.4707` n `13`; crypto_alt avg `-0.5896` n `240`; crypto_major avg `-2.2465` n `8`; equity avg `0.8591` n `169`; fx avg `0.0229` n `6`; index avg `-0.061` n `27`; metal avg `-0.3713` n `21`; unknown avg `43.9481` n `1146`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1294`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0628`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0595`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0549`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0547`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0515`, n `668`, weak_sample_signal
