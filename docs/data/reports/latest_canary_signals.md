# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T15:22:27.774651+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.009` n `13`; crypto_alt avg `0.329` n `240`; crypto_major avg `0.2837` n `8`; equity avg `0.0441` n `212`; fx avg `-0.002` n `6`; index avg `0.001` n `27`; metal avg `0.0005` n `21`; unknown avg `-0.0805` n `1505`
- 1h: commodity avg `0.0209` n `13`; crypto_alt avg `-0.124` n `240`; crypto_major avg `-0.3204` n `8`; equity avg `-0.0113` n `212`; fx avg `-0.0016` n `6`; index avg `-0.03` n `27`; metal avg `0.0048` n `21`; unknown avg `1.2191` n `1479`
- 4h: commodity avg `-0.0553` n `13`; crypto_alt avg `0.1836` n `240`; crypto_major avg `-0.112` n `8`; equity avg `-0.0109` n `212`; fx avg `0.0094` n `6`; index avg `-0.0216` n `27`; metal avg `-0.0314` n `21`; unknown avg `0.5321` n `1459`
- 24h: commodity avg `-0.0397` n `13`; crypto_alt avg `0.5799` n `240`; crypto_major avg `-0.6519` n `8`; equity avg `-0.2168` n `212`; fx avg `0.0057` n `6`; index avg `-0.0767` n `27`; metal avg `-0.3272` n `21`; unknown avg `0.0419` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1475`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
