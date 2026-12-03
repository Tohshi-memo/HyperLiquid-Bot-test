# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T08:07:31.883641+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-4.1466` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `4.0584` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-4.0573` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-3.8671` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0123` n `13`; crypto_alt avg `0.3269` n `240`; crypto_major avg `0.3262` n `8`; equity avg `0.2727` n `168`; fx avg `-0.0235` n `6`; index avg `0.0188` n `27`; metal avg `0.0679` n `21`; unknown avg `5.0198` n `1225`
- 1h: commodity avg `0.0113` n `13`; crypto_alt avg `-0.3427` n `240`; crypto_major avg `-0.3959` n `8`; equity avg `0.1244` n `168`; fx avg `-0.0217` n `6`; index avg `-0.0135` n `27`; metal avg `-0.076` n `21`; unknown avg `-0.4475` n `1217`
- 4h: commodity avg `-0.0828` n `13`; crypto_alt avg `-3.2993` n `240`; crypto_major avg `-4.1401` n `8`; equity avg `-0.273` n `168`; fx avg `0.0411` n `6`; index avg `-0.0817` n `27`; metal avg `0.0065` n `21`; unknown avg `0.5355` n `1169`
- 24h: commodity avg `-0.3038` n `13`; crypto_alt avg `-3.6805` n `240`; crypto_major avg `-6.0925` n `8`; equity avg `2.5112` n `168`; fx avg `-0.1933` n `6`; index avg `0.1705` n `27`; metal avg `0.9166` n `21`; unknown avg `293.3038` n `967`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0587`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0518`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0495`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0447`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0445`, n `668`, weak_sample_signal
