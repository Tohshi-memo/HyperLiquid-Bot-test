# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T13:07:36.796263+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0528` n `13`; crypto_alt avg `-0.3778` n `239`; crypto_major avg `-0.4831` n `8`; equity avg `-0.204` n `168`; fx avg `-0.0051` n `6`; index avg `-0.0128` n `27`; metal avg `-0.0385` n `21`; unknown avg `-0.037` n `1251`
- 1h: commodity avg `0.0167` n `13`; crypto_alt avg `0.1911` n `239`; crypto_major avg `0.4821` n `8`; equity avg `0.3271` n `168`; fx avg `-0.0022` n `6`; index avg `0.0573` n `27`; metal avg `0.0423` n `21`; unknown avg `0.6381` n `1255`
- 4h: commodity avg `-0.0766` n `13`; crypto_alt avg `0.0769` n `239`; crypto_major avg `-0.1275` n `8`; equity avg `-0.2779` n `168`; fx avg `-0.0165` n `6`; index avg `0.0049` n `27`; metal avg `-0.0991` n `21`; unknown avg `122.6809` n `1207`
- 24h: commodity avg `0.1169` n `13`; crypto_alt avg `1.2642` n `239`; crypto_major avg `1.5794` n `8`; equity avg `1.7108` n `168`; fx avg `-0.1339` n `6`; index avg `0.2764` n `27`; metal avg `-0.0906` n `20`; unknown avg `7.2484` n `1019`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0595`, n `668`, weak_sample_signal
