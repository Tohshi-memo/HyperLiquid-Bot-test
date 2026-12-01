# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T21:07:41.375643+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.019` n `13`; crypto_alt avg `-0.1614` n `240`; crypto_major avg `-0.4636` n `8`; equity avg `-0.2212` n `168`; fx avg `-0.0113` n `6`; index avg `-0.0096` n `27`; metal avg `-0.0339` n `21`; unknown avg `2.8405` n `1222`
- 1h: commodity avg `0.0576` n `13`; crypto_alt avg `-0.0969` n `240`; crypto_major avg `-0.1427` n `8`; equity avg `-0.1723` n `168`; fx avg `0.0` n `6`; index avg `0.0111` n `27`; metal avg `-0.0674` n `21`; unknown avg `2.4446` n `1230`
- 4h: commodity avg `-0.0119` n `13`; crypto_alt avg `-0.106` n `240`; crypto_major avg `-0.1154` n `8`; equity avg `0.1497` n `168`; fx avg `0.039` n `6`; index avg `0.0605` n `27`; metal avg `-0.004` n `21`; unknown avg `1.1493` n `1206`
- 24h: commodity avg `1.2478` n `13`; crypto_alt avg `2.4909` n `240`; crypto_major avg `2.3973` n `8`; equity avg `2.8331` n `168`; fx avg `0.0976` n `6`; index avg `0.2845` n `27`; metal avg `0.0709` n `21`; unknown avg `185.1363` n `1084`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0558`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0485`, n `668`, weak_sample_signal
