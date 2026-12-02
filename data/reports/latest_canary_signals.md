# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T23:37:29.801783+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8863` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8469` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.003` n `13`; crypto_alt avg `0.196` n `240`; crypto_major avg `0.021` n `8`; equity avg `-0.0794` n `168`; fx avg `-0.0089` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0516` n `21`; unknown avg `-0.0778` n `1259`
- 1h: commodity avg `-0.0316` n `13`; crypto_alt avg `-0.8626` n `240`; crypto_major avg `-0.8709` n `8`; equity avg `-0.5819` n `168`; fx avg `-0.0191` n `6`; index avg `-0.0648` n `27`; metal avg `-0.1188` n `21`; unknown avg `4.2632` n `1201`
- 4h: commodity avg `-0.0286` n `13`; crypto_alt avg `-1.1591` n `240`; crypto_major avg `-1.9968` n `8`; equity avg `-1.1966` n `168`; fx avg `-0.0118` n `6`; index avg `-0.1105` n `27`; metal avg `-0.1499` n `21`; unknown avg `3.9295` n `1097`
- 24h: commodity avg `0.2079` n `13`; crypto_alt avg `-0.9608` n `240`; crypto_major avg `-1.8613` n `8`; equity avg `-0.4886` n `168`; fx avg `-0.0776` n `6`; index avg `-0.0905` n `27`; metal avg `0.711` n `21`; unknown avg `228.6019` n `984`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0544`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0434`, n `668`, weak_sample_signal
