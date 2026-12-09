# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T12:22:44.485683+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.12` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0278` n `13`; crypto_alt avg `0.1911` n `240`; crypto_major avg `0.3464` n `8`; equity avg `0.1355` n `169`; fx avg `-0.0016` n `6`; index avg `0.0088` n `27`; metal avg `-0.0181` n `21`; unknown avg `0.068` n `1262`
- 1h: commodity avg `0.0327` n `13`; crypto_alt avg `-0.1595` n `240`; crypto_major avg `0.316` n `8`; equity avg `-0.2317` n `169`; fx avg `0.0315` n `6`; index avg `-0.0145` n `27`; metal avg `-0.054` n `21`; unknown avg `1.5845` n `1246`
- 4h: commodity avg `-0.2432` n `13`; crypto_alt avg `-0.2966` n `240`; crypto_major avg `0.8822` n `8`; equity avg `-0.01` n `169`; fx avg `0.037` n `6`; index avg `0.0204` n `27`; metal avg `-0.0171` n `21`; unknown avg `106.6874` n `1180`
- 24h: commodity avg `-0.2549` n `13`; crypto_alt avg `-2.1562` n `240`; crypto_major avg `0.3599` n `8`; equity avg `-1.9439` n `169`; fx avg `0.1916` n `6`; index avg `-0.1513` n `27`; metal avg `0.0138` n `21`; unknown avg `21.9952` n `1086`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
