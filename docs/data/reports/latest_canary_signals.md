# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T17:52:32.104097+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.005` n `13`; crypto_alt avg `-0.0455` n `240`; crypto_major avg `-0.0275` n `8`; equity avg `-0.0016` n `198`; fx avg `-0.001` n `6`; index avg `0.0006` n `27`; metal avg `0.0005` n `21`; unknown avg `-0.3483` n `1372`
- 1h: commodity avg `0.0093` n `13`; crypto_alt avg `-0.2302` n `240`; crypto_major avg `-0.2428` n `8`; equity avg `0.0096` n `198`; fx avg `-0.002` n `6`; index avg `0.0053` n `27`; metal avg `-0.0071` n `21`; unknown avg `0.0633` n `1354`
- 4h: commodity avg `-0.0277` n `13`; crypto_alt avg `-0.8513` n `240`; crypto_major avg `-0.8944` n `8`; equity avg `-0.1716` n `198`; fx avg `0.0063` n `6`; index avg `-0.0229` n `27`; metal avg `0.0477` n `21`; unknown avg `2.5556` n `1342`
- 24h: commodity avg `0.0947` n `13`; crypto_alt avg `-1.0219` n `240`; crypto_major avg `-0.6941` n `8`; equity avg `-0.506` n `198`; fx avg `-0.0431` n `6`; index avg `-0.0722` n `27`; metal avg `0.1494` n `21`; unknown avg `3.331` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
