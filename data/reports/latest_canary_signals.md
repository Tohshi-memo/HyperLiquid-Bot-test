# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T14:52:25.901172+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.5406` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.5026` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.4332` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0229` n `13`; crypto_alt avg `0.2174` n `240`; crypto_major avg `0.3139` n `8`; equity avg `0.6999` n `169`; fx avg `-0.0105` n `6`; index avg `0.0189` n `27`; metal avg `0.0744` n `21`; unknown avg `2.0511` n `1270`
- 1h: commodity avg `-0.0928` n `13`; crypto_alt avg `-0.3698` n `240`; crypto_major avg `-0.4054` n `8`; equity avg `-0.762` n `169`; fx avg `-0.0332` n `6`; index avg `-0.0549` n `27`; metal avg `0.0397` n `21`; unknown avg `205.948` n `1256`
- 4h: commodity avg `-0.2462` n `13`; crypto_alt avg `-1.4827` n `240`; crypto_major avg `-2.6794` n `8`; equity avg `-2.1002` n `169`; fx avg `-0.0261` n `6`; index avg `-0.1768` n `27`; metal avg `-0.1388` n `21`; unknown avg `0.0782` n `1244`
- 24h: commodity avg `-0.2935` n `13`; crypto_alt avg `0.0459` n `240`; crypto_major avg `-0.4144` n `8`; equity avg `-3.716` n `169`; fx avg `-0.0867` n `6`; index avg `-0.2854` n `27`; metal avg `-0.244` n `21`; unknown avg `1.8726` n `1029`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1222`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
