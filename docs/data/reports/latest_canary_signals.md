# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T04:07:25.574106+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.36` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0146` n `13`; crypto_alt avg `-0.1062` n `239`; crypto_major avg `-0.1012` n `8`; equity avg `-0.0414` n `168`; fx avg `0.0007` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0062` n `20`; unknown avg `0.1738` n `1244`
- 1h: commodity avg `0.0093` n `13`; crypto_alt avg `-0.193` n `239`; crypto_major avg `-0.2141` n `8`; equity avg `0.0705` n `168`; fx avg `0.0012` n `6`; index avg `0.0067` n `27`; metal avg `-0.0039` n `20`; unknown avg `213.8939` n `1254`
- 4h: commodity avg `-0.1074` n `13`; crypto_alt avg `-0.4669` n `239`; crypto_major avg `-0.2992` n `8`; equity avg `0.3753` n `168`; fx avg `0.0015` n `6`; index avg `0.0399` n `27`; metal avg `0.0045` n `20`; unknown avg `253.0333` n `1246`
- 24h: commodity avg `0.0954` n `13`; crypto_alt avg `-3.2032` n `239`; crypto_major avg `-1.5211` n `8`; equity avg `0.2627` n `168`; fx avg `-0.0008` n `6`; index avg `0.0123` n `27`; metal avg `0.0265` n `20`; unknown avg `1.3287` n `1061`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1501`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1323`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
