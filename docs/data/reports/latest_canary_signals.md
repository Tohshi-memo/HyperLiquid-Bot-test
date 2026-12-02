# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T08:37:26.349789+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.021` n `13`; crypto_alt avg `0.0983` n `240`; crypto_major avg `0.0484` n `8`; equity avg `-0.0229` n `168`; fx avg `0.0156` n `6`; index avg `-0.0063` n `27`; metal avg `0.0513` n `21`; unknown avg `39.5885` n `1265`
- 1h: commodity avg `0.0708` n `13`; crypto_alt avg `0.5894` n `240`; crypto_major avg `0.6627` n `8`; equity avg `0.2435` n `168`; fx avg `0.0218` n `6`; index avg `0.0165` n `27`; metal avg `0.1611` n `21`; unknown avg `1.2039` n `1235`
- 4h: commodity avg `0.1854` n `13`; crypto_alt avg `0.347` n `240`; crypto_major avg `0.3008` n `8`; equity avg `-0.274` n `168`; fx avg `0.0525` n `6`; index avg `-0.0254` n `27`; metal avg `0.1916` n `21`; unknown avg `4.856` n `1208`
- 24h: commodity avg `1.0616` n `13`; crypto_alt avg `-0.2118` n `240`; crypto_major avg `-0.2602` n `8`; equity avg `0.5766` n `168`; fx avg `-0.0074` n `6`; index avg `0.0627` n `27`; metal avg `-0.0139` n `21`; unknown avg `2.4034` n `1102`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0621`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0554`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0551`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0537`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.048`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0475`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0446`, n `668`, weak_sample_signal
