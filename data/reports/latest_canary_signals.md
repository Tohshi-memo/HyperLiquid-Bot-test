# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T12:07:35.082451+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-4.2898` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `4.0481` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.9211` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.4455` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0091` n `13`; crypto_alt avg `-0.8903` n `240`; crypto_major avg `-1.1083` n `8`; equity avg `-0.4822` n `168`; fx avg `-0.0246` n `6`; index avg `-0.0221` n `27`; metal avg `-0.1341` n `21`; unknown avg `0.999` n `1233`
- 1h: commodity avg `-0.1198` n `13`; crypto_alt avg `-0.1099` n `240`; crypto_major avg `-0.9105` n `8`; equity avg `-0.6137` n `168`; fx avg `-0.0008` n `6`; index avg `-0.0054` n `27`; metal avg `-0.0804` n `21`; unknown avg `180.6365` n `1237`
- 4h: commodity avg `-0.2755` n `13`; crypto_alt avg `-2.4194` n `240`; crypto_major avg `-4.1966` n `8`; equity avg `-1.7511` n `168`; fx avg `-0.0182` n `6`; index avg `-0.1485` n `27`; metal avg `0.0932` n `21`; unknown avg `412.7592` n `1091`
- 24h: commodity avg `-0.7547` n `13`; crypto_alt avg `-5.7704` n `240`; crypto_major avg `-9.2836` n `8`; equity avg `0.8415` n `168`; fx avg `-0.2914` n `6`; index avg `0.0316` n `27`; metal avg `0.8547` n `21`; unknown avg `219.059` n `999`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0584`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0524`, n `668`, weak_sample_signal
