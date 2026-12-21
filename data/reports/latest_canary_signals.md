# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T08:23:00.401530+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `-0.3634` n `240`; crypto_major avg `-0.7083` n `8`; equity avg `-0.1494` n `170`; fx avg `0.0008` n `6`; index avg `-0.0108` n `27`; metal avg `-0.0313` n `21`; unknown avg `0.8771` n `1209`
- 1h: commodity avg `0.0143` n `13`; crypto_alt avg `-0.5484` n `240`; crypto_major avg `-0.8154` n `8`; equity avg `-0.0893` n `170`; fx avg `-0.0268` n `6`; index avg `-0.0194` n `27`; metal avg `-0.1061` n `21`; unknown avg `0.0921` n `1099`
- 4h: commodity avg `-0.2244` n `13`; crypto_alt avg `-0.7367` n `240`; crypto_major avg `-0.3837` n `8`; equity avg `0.3577` n `170`; fx avg `-0.0525` n `6`; index avg `0.0201` n `27`; metal avg `-0.1618` n `21`; unknown avg `0.0198` n `1079`
- 24h: commodity avg `-0.1478` n `13`; crypto_alt avg `-2.6563` n `240`; crypto_major avg `-1.7474` n `8`; equity avg `1.0305` n `170`; fx avg `-0.163` n `6`; index avg `0.0642` n `27`; metal avg `-0.08` n `21`; unknown avg `0.6197` n `935`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0536`, n `668`, weak_sample_signal
