# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T13:52:29.340492+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0077` n `13`; crypto_alt avg `-0.0056` n `240`; crypto_major avg `-0.0114` n `8`; equity avg `-0.0368` n `170`; fx avg `-0.0256` n `6`; index avg `-0.0102` n `27`; metal avg `-0.1024` n `21`; unknown avg `-0.0897` n `1280`
- 1h: commodity avg `-0.0408` n `13`; crypto_alt avg `0.1281` n `240`; crypto_major avg `-0.2996` n `8`; equity avg `-0.5657` n `170`; fx avg `0.008` n `6`; index avg `-0.0737` n `27`; metal avg `-0.0572` n `21`; unknown avg `0.1954` n `1260`
- 4h: commodity avg `-0.036` n `13`; crypto_alt avg `0.5018` n `240`; crypto_major avg `0.7443` n `8`; equity avg `-0.2113` n `170`; fx avg `-0.0948` n `6`; index avg `-0.0677` n `27`; metal avg `0.0838` n `21`; unknown avg `0.2461` n `1246`
- 24h: commodity avg `0.4162` n `13`; crypto_alt avg `3.2606` n `240`; crypto_major avg `3.6827` n `8`; equity avg `3.5743` n `170`; fx avg `-0.1888` n `6`; index avg `0.2962` n `27`; metal avg `0.6297` n `21`; unknown avg `2.3479` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1628`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1497`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.058`, n `668`, weak_sample_signal
