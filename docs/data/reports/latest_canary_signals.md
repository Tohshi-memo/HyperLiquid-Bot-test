# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T15:07:28.623768+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.6112` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `-1.5255` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.2458` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0128` n `13`; crypto_alt avg `-0.0644` n `239`; crypto_major avg `0.1567` n `8`; equity avg `-0.056` n `168`; fx avg `-0.015` n `6`; index avg `0.0291` n `27`; metal avg `0.087` n `21`; unknown avg `1.636` n `1253`
- 1h: commodity avg `0.0374` n `13`; crypto_alt avg `-0.0607` n `239`; crypto_major avg `0.0379` n `8`; equity avg `1.5634` n `168`; fx avg `-0.0312` n `6`; index avg `0.0709` n `27`; metal avg `0.0466` n `21`; unknown avg `4.0199` n `1261`
- 4h: commodity avg `-0.1167` n `13`; crypto_alt avg `-1.0249` n `239`; crypto_major avg `-1.2411` n `8`; equity avg `0.3701` n `168`; fx avg `-0.1026` n `6`; index avg `0.0047` n `27`; metal avg `-0.2844` n `21`; unknown avg `9.2124` n `1245`
- 24h: commodity avg `0.0795` n `13`; crypto_alt avg `-0.6836` n `239`; crypto_major avg `-0.9229` n `8`; equity avg `1.7484` n `168`; fx avg `-0.2564` n `6`; index avg `0.2234` n `27`; metal avg `-0.3605` n `20`; unknown avg `11.1293` n `1023`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
