# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T08:22:32.758824+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0732` n `13`; crypto_alt avg `-0.0301` n `239`; crypto_major avg `-0.0842` n `8`; equity avg `0.0441` n `168`; fx avg `-0.0062` n `6`; index avg `0.0054` n `27`; metal avg `0.0029` n `21`; unknown avg `-0.0938` n `1259`
- 1h: commodity avg `-0.0117` n `13`; crypto_alt avg `0.0214` n `239`; crypto_major avg `0.0812` n `8`; equity avg `0.5524` n `168`; fx avg `0.0465` n `6`; index avg `0.0682` n `27`; metal avg `0.128` n `21`; unknown avg `167.3241` n `1243`
- 4h: commodity avg `0.1688` n `13`; crypto_alt avg `-0.2462` n `239`; crypto_major avg `-0.2086` n `8`; equity avg `-0.1809` n `168`; fx avg `0.0778` n `6`; index avg `-0.0015` n `27`; metal avg `0.2087` n `21`; unknown avg `147.2274` n `1225`
- 24h: commodity avg `-0.0599` n `13`; crypto_alt avg `2.3344` n `239`; crypto_major avg `1.8663` n `8`; equity avg `1.5223` n `168`; fx avg `-0.0238` n `6`; index avg `0.1195` n `27`; metal avg `-0.1095` n `21`; unknown avg `46.9391` n `1067`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0468`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0408`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0403`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0382`, n `668`, weak_sample_signal
