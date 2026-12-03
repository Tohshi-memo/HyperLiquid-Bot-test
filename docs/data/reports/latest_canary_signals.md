# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T05:22:34.075144+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.7894` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.9087` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.8061` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.7828` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_equity_divergence: score `-1.7018` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-1.656` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0209` n `13`; crypto_alt avg `-0.9291` n `240`; crypto_major avg `-1.0499` n `8`; equity avg `-0.1286` n `168`; fx avg `0.0057` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0417` n `21`; unknown avg `50.0772` n `1265`
- 1h: commodity avg `-0.0421` n `13`; crypto_alt avg `-1.403` n `240`; crypto_major avg `-1.7962` n `8`; equity avg `-0.0944` n `168`; fx avg `0.0225` n `6`; index avg `-0.0134` n `27`; metal avg `-0.1402` n `21`; unknown avg `2.7254` n `1245`
- 4h: commodity avg `-0.1362` n `13`; crypto_alt avg `-0.6509` n `240`; crypto_major avg `-1.667` n `8`; equity avg `1.1224` n `168`; fx avg `-0.0647` n `6`; index avg `0.1391` n `27`; metal avg `0.2417` n `21`; unknown avg `295.7125` n `1229`
- 24h: commodity avg `-0.1436` n `13`; crypto_alt avg `-1.3799` n `240`; crypto_major avg `-3.4658` n `8`; equity avg `2.6139` n `168`; fx avg `-0.1639` n `6`; index avg `0.2433` n `27`; metal avg `0.8201` n `21`; unknown avg `235.9269` n `966`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0595`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0543`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0461`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0459`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0448`, n `668`, weak_sample_signal
