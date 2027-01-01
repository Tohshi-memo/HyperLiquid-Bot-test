# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T22:07:52.682555+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.0079` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.5801` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.5789` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.25` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.2022` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.2028` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0929` n `13`; crypto_alt avg `0.1415` n `240`; crypto_major avg `0.0285` n `8`; equity avg `0.0579` n `212`; fx avg `-0.0077` n `6`; index avg `0.0133` n `27`; metal avg `0.007` n `21`; unknown avg `0.0958` n `1461`
- 1h: commodity avg `-0.0167` n `13`; crypto_alt avg `-0.8966` n `240`; crypto_major avg `-1.2193` n `8`; equity avg `-0.239` n `212`; fx avg `-0.0228` n `6`; index avg `-0.0165` n `27`; metal avg `-0.0092` n `21`; unknown avg `1.0677` n `1461`
- 4h: commodity avg `0.383` n `13`; crypto_alt avg `-2.1615` n `240`; crypto_major avg `-2.6249` n `8`; equity avg `-0.4227` n `212`; fx avg `-0.0189` n `6`; index avg `-0.046` n `27`; metal avg `-0.0448` n `21`; unknown avg `1.1133` n `1199`
- 24h: commodity avg `0.4448` n `13`; crypto_alt avg `-0.4802` n `240`; crypto_major avg `-1.7282` n `8`; equity avg `-0.2801` n `212`; fx avg `0.0149` n `6`; index avg `-0.022` n `27`; metal avg `-0.096` n `21`; unknown avg `0.6149` n `1084`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.127`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
