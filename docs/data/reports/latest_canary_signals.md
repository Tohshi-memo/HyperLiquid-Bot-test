# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T15:37:23.501816+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `0.0023` n `240`; crypto_major avg `-0.1833` n `8`; equity avg `-0.0393` n `169`; fx avg `0.0015` n `6`; index avg `-0.0046` n `27`; metal avg `-0.0024` n `21`; unknown avg `1.0822` n `1278`
- 1h: commodity avg `0.0007` n `13`; crypto_alt avg `0.0229` n `240`; crypto_major avg `-0.1834` n `8`; equity avg `-0.0982` n `169`; fx avg `0.0019` n `6`; index avg `-0.011` n `27`; metal avg `-0.004` n `21`; unknown avg `0.8613` n `1259`
- 4h: commodity avg `0.0671` n `13`; crypto_alt avg `0.216` n `240`; crypto_major avg `0.2433` n `8`; equity avg `0.1172` n `169`; fx avg `0.0133` n `6`; index avg `0.0` n `27`; metal avg `0.0182` n `21`; unknown avg `10.1487` n `1229`
- 24h: commodity avg `-0.1358` n `13`; crypto_alt avg `0.6257` n `240`; crypto_major avg `2.6091` n `8`; equity avg `0.725` n `169`; fx avg `-0.0451` n `6`; index avg `0.0651` n `27`; metal avg `0.3097` n `21`; unknown avg `1.8174` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1652`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1417`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
