# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T23:07:40.224192+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2451` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0001` n `13`; crypto_alt avg `-0.2943` n `240`; crypto_major avg `-0.4814` n `8`; equity avg `-0.3312` n `170`; fx avg `0.0037` n `6`; index avg `-0.0369` n `27`; metal avg `0.0145` n `21`; unknown avg `0.5878` n `1247`
- 1h: commodity avg `-0.0227` n `13`; crypto_alt avg `-0.6209` n `240`; crypto_major avg `-0.8114` n `8`; equity avg `-0.6291` n `170`; fx avg `0.0098` n `6`; index avg `-0.0658` n `27`; metal avg `-0.0222` n `21`; unknown avg `20.3394` n `1245`
- 4h: commodity avg `0.0982` n `13`; crypto_alt avg `-0.7386` n `240`; crypto_major avg `-1.3277` n `8`; equity avg `-1.2835` n `170`; fx avg `0.0259` n `6`; index avg `-0.0826` n `27`; metal avg `-0.0626` n `21`; unknown avg `0.8263` n `1197`
- 24h: commodity avg `0.2708` n `13`; crypto_alt avg `4.835` n `240`; crypto_major avg `3.9118` n `8`; equity avg `3.1437` n `170`; fx avg `-0.1183` n `6`; index avg `0.3398` n `27`; metal avg `0.5872` n `21`; unknown avg `287.5416` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1789`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1789`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1631`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
