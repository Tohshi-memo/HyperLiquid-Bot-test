# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T11:52:31.865350+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.1062` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.7018` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.5379` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.7984` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0308` n `13`; crypto_alt avg `1.0953` n `240`; crypto_major avg `0.6834` n `8`; equity avg `0.441` n `168`; fx avg `0.0069` n `6`; index avg `0.0684` n `27`; metal avg `0.1879` n `21`; unknown avg `0.65` n `1265`
- 1h: commodity avg `-0.1581` n `13`; crypto_alt avg `0.4535` n `240`; crypto_major avg `-0.2695` n `8`; equity avg `-0.4351` n `168`; fx avg `0.0314` n `6`; index avg `-0.01` n `27`; metal avg `-0.0024` n `21`; unknown avg `178.3089` n `1253`
- 4h: commodity avg `-0.2721` n `13`; crypto_alt avg `-1.2199` n `240`; crypto_major avg `-2.81` n `8`; equity avg `-1.0116` n `168`; fx avg `-0.0172` n `6`; index avg `-0.1082` n `27`; metal avg `0.2962` n `21`; unknown avg `46.9726` n `1085`
- 24h: commodity avg `-0.7063` n `13`; crypto_alt avg `-4.8889` n `240`; crypto_major avg `-8.3385` n `8`; equity avg `1.2484` n `168`; fx avg `-0.279` n `6`; index avg `0.0491` n `27`; metal avg `1.0112` n `21`; unknown avg `216.1856` n `997`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0616`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
