# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T11:52:31.689732+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.69` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.5167` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.516` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.5141` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.0318` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0091` n `13`; crypto_alt avg `-1.1559` n `240`; crypto_major avg `-1.3494` n `8`; equity avg `-0.2947` n `169`; fx avg `-0.0022` n `6`; index avg `-0.0206` n `27`; metal avg `-0.0326` n `21`; unknown avg `0.2655` n `1269`
- 1h: commodity avg `0.0152` n `13`; crypto_alt avg `-0.8813` n `240`; crypto_major avg `-0.5009` n `8`; equity avg `0.0754` n `169`; fx avg `-0.0014` n `6`; index avg `0.0172` n `27`; metal avg `0.0044` n `21`; unknown avg `178.5827` n `1255`
- 4h: commodity avg `-0.0207` n `13`; crypto_alt avg `-2.2568` n `240`; crypto_major avg `-2.5374` n `8`; equity avg `-0.5056` n `169`; fx avg `-0.0116` n `6`; index avg `-0.0233` n `27`; metal avg `-0.0214` n `21`; unknown avg `168.8949` n `1185`
- 24h: commodity avg `-0.2904` n `13`; crypto_alt avg `-11.7413` n `240`; crypto_major avg `-11.9727` n `8`; equity avg `-1.914` n `169`; fx avg `-0.0115` n `6`; index avg `-0.1843` n `27`; metal avg `0.9031` n `21`; unknown avg `188.5275` n `1073`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
