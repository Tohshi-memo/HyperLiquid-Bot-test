# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T23:07:27.231931+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-10.9551` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `10.9263` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-10.9259` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_commodity_crypto_divergence: score `-9.1963` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `9.0535` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-8.9694` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-8.8911` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `-7.7458` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0183` n `13`; crypto_alt avg `-3.5831` n `240`; crypto_major avg `-3.5273` n `8`; equity avg `-0.566` n `169`; fx avg `-0.0045` n `6`; index avg `-0.0928` n `27`; metal avg `-0.1115` n `21`; unknown avg `-0.5535` n `1248`
- 1h: commodity avg `-0.0225` n `13`; crypto_alt avg `-9.9927` n `240`; crypto_major avg `-9.2188` n `8`; equity avg `-1.473` n `169`; fx avg `-0.0255` n `6`; index avg `-0.1653` n `27`; metal avg `-0.2494` n `21`; unknown avg `133.7119` n `1240`
- 4h: commodity avg `-0.1992` n `13`; crypto_alt avg `-11.4818` n `240`; crypto_major avg `-11.1251` n `8`; equity avg `-2.234` n `169`; fx avg `-0.0236` n `6`; index avg `-0.1988` n `27`; metal avg `-0.17` n `21`; unknown avg `0.3314` n `1137`
- 24h: commodity avg `-0.9154` n `13`; crypto_alt avg `-15.7513` n `240`; crypto_major avg `-16.1599` n `8`; equity avg `-5.6518` n `169`; fx avg `-0.0229` n `6`; index avg `-0.6548` n `27`; metal avg `0.1087` n `21`; unknown avg `9.745` n `1005`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1253`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
