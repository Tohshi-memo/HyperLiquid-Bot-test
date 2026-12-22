# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T11:37:31.365961+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.7729` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.5874` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0808` n `13`; crypto_alt avg `-0.0111` n `240`; crypto_major avg `-0.0131` n `8`; equity avg `-0.0775` n `188`; fx avg `-0.0023` n `6`; index avg `-0.0112` n `27`; metal avg `-0.0085` n `21`; unknown avg `0.1634` n `1318`
- 1h: commodity avg `0.0694` n `13`; crypto_alt avg `-0.1144` n `240`; crypto_major avg `-0.2302` n `8`; equity avg `-0.2271` n `188`; fx avg `-0.0006` n `6`; index avg `-0.0263` n `27`; metal avg `-0.0058` n `21`; unknown avg `-0.1779` n `1240`
- 4h: commodity avg `0.2923` n `13`; crypto_alt avg `0.9704` n `240`; crypto_major avg `1.5028` n `8`; equity avg `-0.2701` n `188`; fx avg `0.0391` n `6`; index avg `-0.0589` n `27`; metal avg `-0.0846` n `21`; unknown avg `-0.1129` n `1186`
- 24h: commodity avg `0.7308` n `13`; crypto_alt avg `-0.8029` n `240`; crypto_major avg `-0.1022` n `8`; equity avg `-3.0211` n `187`; fx avg `0.0672` n `6`; index avg `-0.3321` n `27`; metal avg `-0.5222` n `21`; unknown avg `0.1388` n `994`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
