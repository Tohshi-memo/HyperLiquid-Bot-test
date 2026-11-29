# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T23:37:28.751750+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1818` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0428` n `13`; crypto_alt avg `0.6437` n `239`; crypto_major avg `0.9275` n `8`; equity avg `0.3788` n `168`; fx avg `-0.007` n `6`; index avg `0.0459` n `27`; metal avg `-0.01` n `21`; unknown avg `0.2753` n `1251`
- 1h: commodity avg `-0.0855` n `13`; crypto_alt avg `0.4477` n `239`; crypto_major avg `0.6596` n `8`; equity avg `0.4169` n `168`; fx avg `-0.0358` n `6`; index avg `0.0398` n `27`; metal avg `0.241` n `21`; unknown avg `0.124` n `1229`
- 4h: commodity avg `-0.1565` n `13`; crypto_alt avg `-1.2959` n `239`; crypto_major avg `-1.2091` n `8`; equity avg `-0.5174` n `168`; fx avg `0.0018` n `6`; index avg `-0.0273` n `27`; metal avg `0.1085` n `21`; unknown avg `-0.1138` n `1155`
- 24h: commodity avg `-0.2486` n `13`; crypto_alt avg `-0.5455` n `239`; crypto_major avg `0.3994` n `8`; equity avg `1.2944` n `168`; fx avg `0.0042` n `6`; index avg `0.1655` n `27`; metal avg `0.1676` n `20`; unknown avg `174.9573` n `992`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1479`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1441`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0609`, n `668`, weak_sample_signal
