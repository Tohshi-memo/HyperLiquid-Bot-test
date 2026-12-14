# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T05:22:24.975063+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0243` n `13`; crypto_alt avg `-0.0823` n `240`; crypto_major avg `-0.0212` n `8`; equity avg `-0.1871` n `169`; fx avg `-0.0152` n `6`; index avg `-0.0184` n `27`; metal avg `0.0271` n `21`; unknown avg `0.1894` n `1279`
- 1h: commodity avg `0.0449` n `13`; crypto_alt avg `0.2658` n `240`; crypto_major avg `0.2306` n `8`; equity avg `-0.1439` n `169`; fx avg `-0.01` n `6`; index avg `-0.014` n `27`; metal avg `0.0708` n `21`; unknown avg `0.3867` n `1265`
- 4h: commodity avg `0.0939` n `13`; crypto_alt avg `0.4877` n `240`; crypto_major avg `-0.2644` n `8`; equity avg `-0.9875` n `169`; fx avg `0.0215` n `6`; index avg `-0.0931` n `27`; metal avg `-0.2807` n `21`; unknown avg `2.5238` n `1245`
- 24h: commodity avg `0.2424` n `13`; crypto_alt avg `-0.2227` n `240`; crypto_major avg `-0.9842` n `8`; equity avg `-1.0067` n `169`; fx avg `-0.0415` n `6`; index avg `-0.0432` n `27`; metal avg `-0.2945` n `21`; unknown avg `194.0494` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1587`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
