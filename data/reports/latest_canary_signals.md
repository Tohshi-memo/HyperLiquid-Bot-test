# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T07:37:27.331686+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.021` n `13`; crypto_alt avg `0.089` n `240`; crypto_major avg `0.177` n `8`; equity avg `0.0362` n `169`; fx avg `-0.0101` n `6`; index avg `0.007` n `27`; metal avg `-0.018` n `21`; unknown avg `0.845` n `1277`
- 1h: commodity avg `-0.1629` n `13`; crypto_alt avg `-0.1266` n `240`; crypto_major avg `0.0201` n `8`; equity avg `0.2872` n `169`; fx avg `-0.0134` n `6`; index avg `0.035` n `27`; metal avg `0.0021` n `21`; unknown avg `0.4385` n `1263`
- 4h: commodity avg `-0.0047` n `13`; crypto_alt avg `0.4238` n `240`; crypto_major avg `0.5868` n `8`; equity avg `0.3165` n `169`; fx avg `0.0215` n `6`; index avg `0.0212` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.4246` n `1203`
- 24h: commodity avg `0.1616` n `13`; crypto_alt avg `-0.3767` n `240`; crypto_major avg `-0.9643` n `8`; equity avg `-0.6984` n `169`; fx avg `-0.0337` n `6`; index avg `-0.0247` n `27`; metal avg `-0.332` n `21`; unknown avg `837.7621` n `1022`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
