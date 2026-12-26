# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T02:07:28.230320+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0293` n `13`; crypto_alt avg `-0.0541` n `240`; crypto_major avg `-0.1698` n `8`; equity avg `-0.0118` n `198`; fx avg `0.0016` n `6`; index avg `-0.0008` n `27`; metal avg `0.0039` n `21`; unknown avg `0.2169` n `1356`
- 1h: commodity avg `-0.048` n `13`; crypto_alt avg `0.0062` n `240`; crypto_major avg `0.0736` n `8`; equity avg `0.0082` n `198`; fx avg `0.0035` n `6`; index avg `-0.0046` n `27`; metal avg `0.0305` n `21`; unknown avg `-0.3717` n `1356`
- 4h: commodity avg `-0.1217` n `13`; crypto_alt avg `0.3473` n `240`; crypto_major avg `-0.4516` n `8`; equity avg `-0.0549` n `198`; fx avg `0.0263` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0325` n `21`; unknown avg `131.8635` n `1294`
- 24h: commodity avg `0.0525` n `13`; crypto_alt avg `0.1881` n `240`; crypto_major avg `0.0242` n `8`; equity avg `-0.367` n `198`; fx avg `0.0118` n `6`; index avg `-0.0468` n `27`; metal avg `0.0646` n `21`; unknown avg `160.9262` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
