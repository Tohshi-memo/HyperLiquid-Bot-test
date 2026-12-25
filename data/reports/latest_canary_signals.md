# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T18:22:31.257070+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0039` n `13`; crypto_alt avg `0.2324` n `240`; crypto_major avg `0.3855` n `8`; equity avg `0.0223` n `198`; fx avg `0.0` n `6`; index avg `0.002` n `27`; metal avg `0.0067` n `21`; unknown avg `0.2286` n `1372`
- 1h: commodity avg `-0.1056` n `13`; crypto_alt avg `0.0004` n `240`; crypto_major avg `0.152` n `8`; equity avg `0.0291` n `198`; fx avg `-0.0054` n `6`; index avg `0.0039` n `27`; metal avg `-0.0128` n `21`; unknown avg `-0.2978` n `1354`
- 4h: commodity avg `-0.0976` n `13`; crypto_alt avg `-0.5806` n `240`; crypto_major avg `-0.5203` n `8`; equity avg `-0.05` n `198`; fx avg `0.0104` n `6`; index avg `-0.0067` n `27`; metal avg `0.0381` n `21`; unknown avg `2.0332` n `1340`
- 24h: commodity avg `0.0016` n `13`; crypto_alt avg `-0.1456` n `240`; crypto_major avg `0.712` n `8`; equity avg `-0.0352` n `198`; fx avg `-0.053` n `6`; index avg `-0.0389` n `27`; metal avg `0.1038` n `21`; unknown avg `4.2137` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1069`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
