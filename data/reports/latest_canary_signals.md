# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T00:37:28.329104+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- polymarket_volume_spike: score `2.51` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.4688` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0051` n `13`; crypto_alt avg `-0.1415` n `240`; crypto_major avg `-0.0724` n `8`; equity avg `0.047` n `206`; fx avg `-0.0228` n `6`; index avg `0.0122` n `27`; metal avg `0.0043` n `21`; unknown avg `-0.0367` n `1371`
- 1h: commodity avg `-0.1533` n `13`; crypto_alt avg `0.271` n `240`; crypto_major avg `0.2475` n `8`; equity avg `-0.0972` n `206`; fx avg `0.0285` n `6`; index avg `-0.0169` n `27`; metal avg `0.0006` n `21`; unknown avg `0.004` n `1327`
- 4h: commodity avg `-0.4833` n `13`; crypto_alt avg `-1.5977` n `240`; crypto_major avg `-1.523` n `8`; equity avg `-0.3014` n `206`; fx avg `0.0128` n `6`; index avg `-0.0542` n `27`; metal avg `-0.2593` n `21`; unknown avg `2.9853` n `1211`
- 24h: commodity avg `-0.5147` n `13`; crypto_alt avg `-1.3004` n `240`; crypto_major avg `-0.6072` n `8`; equity avg `-0.1884` n `206`; fx avg `0.0205` n `6`; index avg `-0.0351` n `27`; metal avg `-0.1018` n `21`; unknown avg `171.2484` n `1011`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1216`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
