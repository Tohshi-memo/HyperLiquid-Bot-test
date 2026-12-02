# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T02:22:30.004400+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0016` n `13`; crypto_alt avg `0.1386` n `240`; crypto_major avg `0.2068` n `8`; equity avg `-0.1556` n `168`; fx avg `0.0046` n `6`; index avg `-0.0205` n `27`; metal avg `0.0038` n `21`; unknown avg `0.116` n `1264`
- 1h: commodity avg `0.0171` n `13`; crypto_alt avg `0.0589` n `240`; crypto_major avg `0.0737` n `8`; equity avg `-0.4823` n `168`; fx avg `-0.005` n `6`; index avg `-0.0496` n `27`; metal avg `-0.0568` n `21`; unknown avg `136.1822` n `1260`
- 4h: commodity avg `0.1009` n `13`; crypto_alt avg `-0.8967` n `240`; crypto_major avg `-0.6274` n `8`; equity avg `-0.3987` n `168`; fx avg `-0.0433` n `6`; index avg `0.0368` n `27`; metal avg `-0.2679` n `21`; unknown avg `-0.4109` n `1232`
- 24h: commodity avg `1.2914` n `13`; crypto_alt avg `-1.207` n `240`; crypto_major avg `-1.1801` n `8`; equity avg `0.8174` n `168`; fx avg `0.0282` n `6`; index avg `0.1278` n `27`; metal avg `-0.0884` n `21`; unknown avg `1.8666` n `1104`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0547`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0541`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0473`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `-0.0461`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0458`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0454`, n `668`, weak_sample_signal
