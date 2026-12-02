# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T18:37:28.994590+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0186` n `13`; crypto_alt avg `-0.1739` n `240`; crypto_major avg `-0.2637` n `8`; equity avg `-0.2073` n `168`; fx avg `-0.0042` n `6`; index avg `-0.0225` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.2014` n `1265`
- 1h: commodity avg `0.0746` n `13`; crypto_alt avg `-0.5222` n `240`; crypto_major avg `-0.3614` n `8`; equity avg `-0.1683` n `168`; fx avg `0.0006` n `6`; index avg `-0.0084` n `27`; metal avg `0.0899` n `21`; unknown avg `0.9512` n `1263`
- 4h: commodity avg `-0.2972` n `13`; crypto_alt avg `-0.7461` n `240`; crypto_major avg `-0.4307` n `8`; equity avg `0.8665` n `168`; fx avg `-0.0717` n `6`; index avg `0.0715` n `27`; metal avg `0.102` n `21`; unknown avg `5.3122` n `1237`
- 24h: commodity avg `0.0621` n `13`; crypto_alt avg `-1.4309` n `240`; crypto_major avg `-1.7521` n `8`; equity avg `-0.2063` n `168`; fx avg `-0.0517` n `6`; index avg `0.0137` n `27`; metal avg `0.7965` n `21`; unknown avg `8.924` n `1110`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0528`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0509`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.049`, n `668`, weak_sample_signal
