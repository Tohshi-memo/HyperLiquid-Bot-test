# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T05:07:34.277330+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0064` n `13`; crypto_alt avg `-0.0427` n `240`; crypto_major avg `0.0269` n `8`; equity avg `-0.009` n `206`; fx avg `0.0015` n `6`; index avg `-0.0021` n `27`; metal avg `0.0014` n `21`; unknown avg `4.2221` n `1353`
- 1h: commodity avg `-0.0087` n `13`; crypto_alt avg `-0.2322` n `240`; crypto_major avg `-0.2301` n `8`; equity avg `-0.0219` n `206`; fx avg `0.0003` n `6`; index avg `0.0` n `27`; metal avg `0.0043` n `21`; unknown avg `7.142` n `1351`
- 4h: commodity avg `-0.0239` n `13`; crypto_alt avg `0.1012` n `240`; crypto_major avg `0.0409` n `8`; equity avg `0.0939` n `206`; fx avg `-0.0295` n `6`; index avg `-0.0035` n `27`; metal avg `0.0205` n `21`; unknown avg `134.3948` n `1217`
- 24h: commodity avg `-0.092` n `13`; crypto_alt avg `-0.8531` n `240`; crypto_major avg `0.2727` n `8`; equity avg `0.6331` n `203`; fx avg `-0.0506` n `6`; index avg `0.0002` n `27`; metal avg `0.0431` n `21`; unknown avg `158.1523` n `1021`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
