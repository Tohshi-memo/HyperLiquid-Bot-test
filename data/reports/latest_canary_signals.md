# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T22:22:26.817603+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.552` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.44` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-1.9885` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.9805` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.6669` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1059` n `13`; crypto_alt avg `0.1649` n `240`; crypto_major avg `0.3366` n `8`; equity avg `0.0459` n `212`; fx avg `-0.0066` n `6`; index avg `-0.0003` n `27`; metal avg `0.0038` n `21`; unknown avg `0.4218` n `1505`
- 1h: commodity avg `0.1153` n `13`; crypto_alt avg `0.0977` n `240`; crypto_major avg `-0.0222` n `8`; equity avg `0.0084` n `212`; fx avg `-0.0254` n `6`; index avg `0.0068` n `27`; metal avg `0.0058` n `21`; unknown avg `0.4917` n `1455`
- 4h: commodity avg `0.5267` n `13`; crypto_alt avg `-1.7999` n `240`; crypto_major avg `-2.0253` n `8`; equity avg `-0.3584` n `212`; fx avg `-0.0291` n `6`; index avg `-0.0448` n `27`; metal avg `-0.0368` n `21`; unknown avg `0.2504` n `1195`
- 24h: commodity avg `0.5856` n `13`; crypto_alt avg `-0.5488` n `240`; crypto_major avg `-1.7294` n `8`; equity avg `-0.2535` n `212`; fx avg `0.0047` n `6`; index avg `-0.0311` n `27`; metal avg `-0.0997` n `21`; unknown avg `0.0537` n `1080`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1251`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
