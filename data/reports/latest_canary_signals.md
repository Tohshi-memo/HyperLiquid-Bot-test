# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T03:37:29.933903+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0056` n `13`; crypto_alt avg `0.0522` n `240`; crypto_major avg `-0.0966` n `8`; equity avg `-0.0048` n `198`; fx avg `-0.0017` n `6`; index avg `-0.0012` n `27`; metal avg `0.0001` n `21`; unknown avg `-0.0822` n `1364`
- 1h: commodity avg `-0.0164` n `13`; crypto_alt avg `-0.1418` n `240`; crypto_major avg `-0.3981` n `8`; equity avg `-0.1672` n `198`; fx avg `0.0028` n `6`; index avg `-0.011` n `27`; metal avg `-0.0103` n `21`; unknown avg `0.7221` n `1350`
- 4h: commodity avg `-0.0638` n `13`; crypto_alt avg `-0.1749` n `240`; crypto_major avg `-0.0307` n `8`; equity avg `-0.249` n `198`; fx avg `-0.0181` n `6`; index avg `-0.0188` n `27`; metal avg `-0.0276` n `21`; unknown avg `1.6043` n `1334`
- 24h: commodity avg `-0.51` n `13`; crypto_alt avg `2.1726` n `240`; crypto_major avg `2.6449` n `8`; equity avg `0.7984` n `198`; fx avg `0.0086` n `6`; index avg `0.0122` n `27`; metal avg `0.1002` n `21`; unknown avg `0.41` n `1090`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1356`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0561`, n `668`, weak_sample_signal
