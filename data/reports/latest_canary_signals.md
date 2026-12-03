# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T07:22:25.960619+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-4.3353` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-4.2818` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `4.257` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-4.2399` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `1.305` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0183` n `13`; crypto_alt avg `-0.6694` n `240`; crypto_major avg `-0.7916` n `8`; equity avg `-0.1764` n `168`; fx avg `-0.007` n `6`; index avg `-0.0375` n `27`; metal avg `-0.1007` n `21`; unknown avg `5.577` n `1255`
- 1h: commodity avg `-0.0148` n `13`; crypto_alt avg `-0.8812` n `240`; crypto_major avg `-1.3611` n `8`; equity avg `-0.1796` n `168`; fx avg `0.0171` n `6`; index avg `-0.0561` n `27`; metal avg `0.0212` n `21`; unknown avg `1.3145` n `1239`
- 4h: commodity avg `-0.0688` n `13`; crypto_alt avg `-3.2789` n `240`; crypto_major avg `-4.3087` n `8`; equity avg `-0.0269` n `168`; fx avg `0.0321` n `6`; index avg `-0.0517` n `27`; metal avg `0.0266` n `21`; unknown avg `0.1721` n `1187`
- 24h: commodity avg `-0.2225` n `13`; crypto_alt avg `-3.3619` n `240`; crypto_major avg `-5.5884` n `8`; equity avg `2.691` n `168`; fx avg `-0.1647` n `6`; index avg `0.1972` n `27`; metal avg `1.0282` n `21`; unknown avg `229.8109` n `957`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0576`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0495`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0482`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.048`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0435`, n `668`, weak_sample_signal
