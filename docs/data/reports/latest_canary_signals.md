# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T15:37:36.985921+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0761` n `13`; crypto_alt avg `-0.1906` n `240`; crypto_major avg `-0.2824` n `8`; equity avg `-0.0708` n `170`; fx avg `-0.0111` n `6`; index avg `-0.0073` n `27`; metal avg `0.0274` n `21`; unknown avg `0.8144` n `1278`
- 1h: commodity avg `-0.0137` n `13`; crypto_alt avg `0.4919` n `240`; crypto_major avg `0.5013` n `8`; equity avg `0.494` n `170`; fx avg `-0.0025` n `6`; index avg `0.0966` n `27`; metal avg `-0.0752` n `21`; unknown avg `1.045` n `1256`
- 4h: commodity avg `-0.2434` n `13`; crypto_alt avg `0.7785` n `240`; crypto_major avg `0.2456` n `8`; equity avg `1.3435` n `170`; fx avg `-0.1251` n `6`; index avg `0.1372` n `27`; metal avg `0.0724` n `21`; unknown avg `1.5001` n `1246`
- 24h: commodity avg `0.4186` n `13`; crypto_alt avg `5.2755` n `240`; crypto_major avg `5.9121` n `8`; equity avg `5.8783` n `170`; fx avg `-0.2195` n `6`; index avg `0.5474` n `27`; metal avg `0.8329` n `21`; unknown avg `5.391` n `1098`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1664`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1392`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1368`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0594`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0569`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0569`, n `668`, weak_sample_signal
