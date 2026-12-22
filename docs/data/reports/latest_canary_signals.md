# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T15:22:31.645063+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.047` n `13`; crypto_alt avg `-0.2584` n `240`; crypto_major avg `-0.3735` n `8`; equity avg `0.615` n `188`; fx avg `-0.0178` n `6`; index avg `0.0643` n `27`; metal avg `0.0596` n `21`; unknown avg `0.8656` n `1368`
- 1h: commodity avg `-0.0648` n `13`; crypto_alt avg `-0.3443` n `240`; crypto_major avg `-0.3232` n `8`; equity avg `0.1631` n `188`; fx avg `-0.0188` n `6`; index avg `0.0273` n `27`; metal avg `0.283` n `21`; unknown avg `-0.2067` n `1344`
- 4h: commodity avg `0.3186` n `13`; crypto_alt avg `-0.9413` n `240`; crypto_major avg `-0.7968` n `8`; equity avg `0.0554` n `188`; fx avg `0.0059` n `6`; index avg `0.0284` n `27`; metal avg `0.2298` n `21`; unknown avg `0.0141` n `1286`
- 24h: commodity avg `0.7526` n `13`; crypto_alt avg `-1.2572` n `240`; crypto_major avg `-0.6852` n `8`; equity avg `-1.6015` n `188`; fx avg `0.025` n `6`; index avg `-0.155` n `27`; metal avg `-0.0578` n `21`; unknown avg `-0.2408` n `992`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
