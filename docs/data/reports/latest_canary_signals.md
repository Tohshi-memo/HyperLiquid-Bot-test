# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T12:22:27.345351+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.0` - News risk is high; compare crypto drawdown vs metal/index behavior.
- 4h_index_leads_crypto: score `1.1529` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `0.0138` n `240`; crypto_major avg `0.0585` n `8`; equity avg `0.0181` n `169`; fx avg `0.0162` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0038` n `21`; unknown avg `66.0313` n `1270`
- 1h: commodity avg `0.0033` n `13`; crypto_alt avg `-0.427` n `240`; crypto_major avg `-0.3107` n `8`; equity avg `-0.0831` n `169`; fx avg `0.0191` n `6`; index avg `-0.0027` n `27`; metal avg `0.0021` n `21`; unknown avg `129.1862` n `1228`
- 4h: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.5824` n `240`; crypto_major avg `-1.1768` n `8`; equity avg `-0.364` n `169`; fx avg `0.0171` n `6`; index avg `-0.0239` n `27`; metal avg `0.0062` n `21`; unknown avg `131.6198` n `1222`
- 24h: commodity avg `0.0871` n `13`; crypto_alt avg `0.4096` n `240`; crypto_major avg `0.0266` n `8`; equity avg `0.2015` n `169`; fx avg `0.0287` n `6`; index avg `0.0153` n `27`; metal avg `0.04` n `21`; unknown avg `90.8111` n `1105`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1672`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1501`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1407`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
