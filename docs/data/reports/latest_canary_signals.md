# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T04:07:34.619639+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.7606` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7589` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.5504` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.014` n `13`; crypto_alt avg `-0.5161` n `240`; crypto_major avg `-0.7767` n `8`; equity avg `-0.0957` n `198`; fx avg `-0.0021` n `6`; index avg `-0.0048` n `27`; metal avg `-0.0112` n `21`; unknown avg `4.2018` n `1346`
- 1h: commodity avg `-0.0111` n `13`; crypto_alt avg `-0.6408` n `240`; crypto_major avg `-0.932` n `8`; equity avg `-0.0773` n `198`; fx avg `-0.0011` n `6`; index avg `-0.014` n `27`; metal avg `-0.0136` n `21`; unknown avg `2.1899` n `1346`
- 4h: commodity avg `-0.0684` n `13`; crypto_alt avg `-0.6719` n `240`; crypto_major avg `-1.7769` n `8`; equity avg `-0.2265` n `198`; fx avg `0.0088` n `6`; index avg `-0.0163` n `27`; metal avg `-0.018` n `21`; unknown avg `10.6511` n `1326`
- 24h: commodity avg `0.0653` n `13`; crypto_alt avg `-0.3855` n `240`; crypto_major avg `-1.3725` n `8`; equity avg `-0.331` n `198`; fx avg `0.0213` n `6`; index avg `-0.0469` n `27`; metal avg `0.0357` n `21`; unknown avg `10.4289` n `1068`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
